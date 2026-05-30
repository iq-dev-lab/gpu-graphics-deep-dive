# Chapter 5.1. WebGL 상태 머신 모델

> **🎯 핵심 질문**: WebGL의 `gl.bindBuffer()` 한 줄이 왜 보이지 않는 전역 상태를 바꾸는가? 그리고 그 설계가 왜 모던 GPU 시대에 병목이 되었는가?

## 🔍 왜 이게 존재하는가

WebGL은 OpenGL ES 2.0/3.0의 자바스크립트 바인딩이다. OpenGL은 1992년 SGI 워크스테이션 시절에 설계된 API로, 당시 그래픽스 하드웨어는 단일 고정 파이프라인(fixed-function pipeline)을 가지고 있었고, CPU와 GPU가 메모리를 직접 공유하거나 매우 단순한 명령 큐로 통신했다. 이런 환경에서 가장 자연스러운 추상화는 **전역 상태 머신(global state machine)** 이었다.

상태 머신 모델이란 이런 것이다: "현재 어떤 버퍼가 바인딩되어 있는가, 어떤 셰이더 프로그램이 사용 중인가, 어떤 텍스처 유닛에 무엇이 묶여 있는가, 블렌딩 모드는 무엇인가" 같은 수백 개의 상태(state) 변수가 컨텍스트(context) 안에 숨어 있다. 드로우콜(`gl.drawArrays`, `gl.drawElements`)을 호출하는 순간, GPU는 "지금 이 컨텍스트에 설정된 모든 상태"를 읽어서 렌더링을 시작한다.

이 모델이 존재하는 이유는 단순함이다. API 사용자는 객체 핸들(handle)만 알면 되고, 컴플렉스한 파이프라인 객체를 미리 만들 필요가 없다. 그러나 모던 GPU는 수십 개의 코어와 깊은 파이프라인을 가졌고, "상태가 바뀔 때마다 드라이버가 셰이더를 재컴파일하고 파이프라인을 재구성"해야 하는 비용이 폭발적으로 커졌다. WebGPU는 이 모델을 버리기 위해 태어났다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "gl.bindBuffer는 그냥 어떤 버퍼를 쓸지 알려주는 단순한 호출이다."**

실제로는 그렇지 않다. `gl.bindBuffer(gl.ARRAY_BUFFER, vbo)`는 컨텍스트 내부의 "현재 ARRAY_BUFFER 슬롯"이라는 전역 변수를 바꾸는 행위다. 그 다음에 호출하는 `gl.vertexAttribPointer()`, `gl.bufferData()` 같은 모든 함수가 이 슬롯을 암묵적으로 참조한다. 즉, 한 줄의 부수 효과(side effect)가 다음 수십 줄의 의미를 바꾼다.

**오해 2: "드로우콜은 GPU에 명령을 보내는 것이니까 빠르겠지."**

WebGL의 드로우콜은 사실상 **CPU 측 작업**이 대부분이다. 드라이버는 현재 상태 스냅샷을 캡처해서 검증(validation)하고, 셰이더 변경이 있으면 파이프라인 객체를 다시 빌드하고, 명령 버퍼에 인코딩한다. 이 과정이 드로우콜당 수십 마이크로초가 걸리는 게 일반적이다. 1000개의 드로우콜이면 16ms 프레임 예산이 통째로 날아간다.

**오해 3: "상태를 자주 바꿔도 어차피 GPU가 알아서 한다."**

GPU 드라이버는 상태 변경의 영향 범위를 추론해야 한다. 텍스처 바인딩 하나만 바꿨는데 셰이더 상수 레이아웃이 영향을 받을 수도 있다. 드라이버는 "이번 드로우콜에서 실제로 무엇이 바뀌었는가"를 매번 재계산하고, 필요하면 GPU 측 상태 캐시(state cache)를 무효화한다.

## ✨ 올바른 이해와 사용

WebGL 컨텍스트는 거대한 구조체라고 생각하면 된다. 의사 코드로 표현하면:

```c
struct WebGLContext {
    GLuint currentArrayBuffer;
    GLuint currentElementBuffer;
    GLuint currentProgram;
    GLuint currentTextureUnits[32]; // TEXTURE0 ~ TEXTURE31
    GLuint activeTextureUnit;
    BlendState blendState;
    DepthState depthState;
    ViewportRect viewport;
    // ... 수백 개의 상태 더
};
```

`gl.bindBuffer(gl.ARRAY_BUFFER, vbo)`는 `ctx.currentArrayBuffer = vbo` 한 줄에 해당한다. 그리고 `gl.drawArrays(gl.TRIANGLES, 0, 3)`은 "현재 컨텍스트 상태를 모두 읽어서 GPU에 보내라"는 의미다.

올바른 WebGL 사용법은 **상태 변경 횟수를 최소화**하는 것이다:

```javascript
// 나쁜 예: 객체마다 모든 상태를 다시 설정
for (const obj of objects) {
    gl.useProgram(obj.program);
    gl.bindBuffer(gl.ARRAY_BUFFER, obj.vbo);
    gl.bindTexture(gl.TEXTURE_2D, obj.texture);
    gl.uniform4fv(uColorLoc, obj.color);
    gl.drawArrays(gl.TRIANGLES, 0, obj.count);
}

// 좋은 예: 같은 프로그램/텍스처를 쓰는 객체끼리 정렬
objects.sort((a, b) => a.program - b.program || a.texture - b.texture);
let lastProgram = null, lastTexture = null;
for (const obj of objects) {
    if (obj.program !== lastProgram) {
        gl.useProgram(obj.program);
        lastProgram = obj.program;
    }
    if (obj.texture !== lastTexture) {
        gl.bindTexture(gl.TEXTURE_2D, obj.texture);
        lastTexture = obj.texture;
    }
    gl.bindBuffer(gl.ARRAY_BUFFER, obj.vbo);
    gl.uniform4fv(uColorLoc, obj.color);
    gl.drawArrays(gl.TRIANGLES, 0, obj.count);
}
```

이런 패턴을 **상태 정렬(state sorting)** 또는 **드로우콜 배칭(batching)** 이라고 부른다. 모든 WebGL 엔진(Three.js, Babylon.js)은 내부적으로 이 작업을 한다.

## 🔬 내부 동작 원리

드로우콜 한 번이 호출되었을 때 브라우저와 드라이버가 하는 일을 풀어보면:

```
gl.drawArrays(gl.TRIANGLES, 0, 1000)
    ↓
[1] 자바스크립트 → C++ 바인딩 호출 (V8 → Blink)
    ↓
[2] WebGL 검증 레이어
    - 현재 컨텍스트가 유효한가?
    - 활성 프로그램의 attribute가 모두 바인딩되어 있는가?
    - 텍스처 포맷이 셰이더 샘플러와 호환되는가?
    - 프레임버퍼가 완성되었는가(framebuffer complete)?
    ↓
[3] ANGLE (Almost Native Graphics Layer Engine)
    - WebGL 호출을 네이티브 백엔드로 변환
    - Windows: D3D11/D3D9
    - macOS: Metal (구버전은 OpenGL)
    - Linux: OpenGL/Vulkan
    ↓
[4] 네이티브 그래픽스 드라이버
    - 상태 변경 추적 (dirty state tracking)
    - 셰이더 패치/리컴파일 (필요 시)
    - 파이프라인 객체 캐시 조회 또는 생성
    - 커맨드 버퍼에 인코딩
    ↓
[5] GPU 큐 제출 (드라이버 판단으로 지연 가능)
```

가장 비싼 단계는 [2]번 검증과 [4]번의 파이프라인 객체 생성이다. 검증은 자바스크립트가 GPU 메모리를 직접 망가뜨리지 못하도록 모든 인자를 확인하는 과정이고, 파이프라인 객체는 셰이더와 상태가 결합된 GPU 실행 단위인데 WebGL은 이걸 명시적으로 노출하지 않으므로 드라이버가 매번 추론한다.

특히 셰이더 변경(`gl.useProgram`)은 드라이버가 새로운 파이프라인을 빌드해야 할 수 있어 첫 호출에서 수 밀리초가 걸릴 수 있다. 이를 **셰이더 컴파일 스톨(shader compile stall)** 이라고 하며, 게임 첫 실행 시 "끊김"의 주범이다.

## 💻 실험으로 확인하기

같은 화면을 다른 방식으로 그려서 CPU 비용 차이를 측정해보자:

```javascript
// 실험: 1만 개의 사각형을 그릴 때 상태 변경 빈도의 영향
const gl = canvas.getContext('webgl2');
// ... 셰이더, 버퍼 셋업 생략

function measure(label, fn) {
    gl.finish(); // 이전 작업 완료 대기
    const t0 = performance.now();
    for (let i = 0; i < 100; i++) fn(); // 100프레임 시뮬레이션
    gl.finish();
    const t1 = performance.now();
    console.log(`${label}: ${(t1 - t0).toFixed(2)}ms`);
}

// 케이스 A: 매 드로우콜마다 상태 변경
measure('상태 변경 매번', () => {
    for (let i = 0; i < 10000; i++) {
        gl.bindBuffer(gl.ARRAY_BUFFER, vbos[i % 4]);
        gl.bindTexture(gl.TEXTURE_2D, textures[i % 4]);
        gl.uniform4fv(uColorLoc, colors[i % 4]);
        gl.drawArrays(gl.TRIANGLES, 0, 6);
    }
});

// 케이스 B: 상태별 정렬 후 그룹 드로우
measure('상태 정렬', () => {
    for (let group = 0; group < 4; group++) {
        gl.bindBuffer(gl.ARRAY_BUFFER, vbos[group]);
        gl.bindTexture(gl.TEXTURE_2D, textures[group]);
        gl.uniform4fv(uColorLoc, colors[group]);
        for (let i = 0; i < 2500; i++) {
            gl.drawArrays(gl.TRIANGLES, 0, 6);
        }
    }
});

// 케이스 C: 인스턴싱으로 드로우콜 1회
measure('인스턴싱', () => {
    gl.bindBuffer(gl.ARRAY_BUFFER, instanceBuffer);
    gl.drawArraysInstanced(gl.TRIANGLES, 0, 6, 10000);
});
```

전형적인 결과는 A: 800ms, B: 200ms, C: 30ms 정도다. 같은 픽셀을 그렸는데 27배 차이가 나는 이유는 모두 **CPU 측 드라이버 오버헤드** 때문이다.

## ⚡ 성능 임팩트

WebGL 드로우콜 한 번의 CPU 비용을 데스크톱 크롬 기준으로 분해하면 대략 이렇다 (M1 Mac, Chrome 120 측정 기준):

| 단계 | 시간 (마이크로초) | 설명 |
|---|---|---|
| JS → C++ 바인딩 | 1–2 μs | V8 콜 오버헤드 |
| WebGL 검증 | 5–15 μs | 인자 체크, FBO 상태 |
| ANGLE 변환 | 3–10 μs | 백엔드 API 호출 변환 |
| 드라이버 상태 갱신 | 10–50 μs | dirty state 처리 |
| **합계** | **20–80 μs** | 드로우콜 1회당 |

60fps 프레임 예산 16.6ms 중 50%인 8ms를 GPU 명령 인코딩에 쓴다고 하면, 200~400 드로우콜이 한계다. 모바일에서는 이게 더 빠듯해서 100~200개가 실용적 상한이다.

이 한계가 모던 UI/게임 엔진이 **드로우콜 배칭, 인스턴싱, 텍스처 아틀라스, GPU 컬링**을 도입한 이유다. 그리고 결국 WebGPU 같은 **명시적 API**가 필요해진 이유이기도 하다.

## 🤔 트레이드오프

WebGL 상태 머신 모델의 장점:
- API가 단순하다. 객체 핸들만 알면 된다.
- 초기 학습 곡선이 완만하다.
- 작은 씬(scene)에서는 오버헤드가 무시할 만하다.

단점:
- 드로우콜당 CPU 오버헤드가 크다 (마이크로초 단위 누적).
- 멀티스레드 인코딩이 불가능하다. 컨텍스트가 단일 스레드 전역 상태이기 때문.
- 드라이버가 매번 상태를 추론해야 해서 예측 불가능한 스파이크가 생긴다.
- GPU의 명시적 동기화 의도를 표현할 수 없다.

WebGL은 "작고 단순한 그래픽스에는 충분히 좋지만, 모던 GPU의 성능을 다 끌어내기에는 추상화가 너무 두껍다"는 것이 합의된 평가다. 그래서 등장한 것이 다음 장에서 다룰 WebGPU다.

## 📌 핵심 정리

- WebGL은 OpenGL ES 기반의 **전역 상태 머신** API다.
- `gl.bindBuffer`, `gl.useProgram` 같은 호출은 컨텍스트 내부의 숨겨진 슬롯을 변경하는 **부수 효과**다.
- 드로우콜은 GPU 명령이 아니라 **CPU 측 상태 캡처 + 검증 + 인코딩**이 대부분이다.
- 드로우콜당 20~80μs의 CPU 비용은 100~400개 드로우콜에서 프레임 예산을 모두 소진한다.
- 성능 최적화는 결국 **상태 변경 횟수 줄이기**(정렬, 배칭, 인스턴싱)다.
- 이 모델의 한계가 WebGPU 같은 명시적 API의 등장 이유다.

## 🤔 생각해볼 문제

1. WebGL 컨텍스트가 단일 스레드에서만 동작해야 하는 이유는 무엇인가? 멀티스레드로 만들면 어떤 문제가 생기는가?
2. ANGLE이 macOS에서 Metal을 백엔드로 쓰는데, WebGL의 상태 머신 모델을 Metal의 명시적 모델로 변환하는 비용은 어디에 숨겨져 있을까?
3. 같은 1만 개 사각형을 그릴 때, 모바일 사파리(iOS)와 안드로이드 크롬에서 성능 차이가 큰 이유를 백엔드(Metal vs Vulkan) 관점에서 설명해보라.
4. Three.js의 `mesh.renderOrder` 속성은 결국 무엇을 위해 존재하는가? 상태 머신 모델과 연결지어 설명하라.
5. WebGL2의 Uniform Buffer Object(UBO)가 개별 uniform 호출보다 빠른 이유는 무엇인가? 상태 변경 횟수 관점에서 답하라.

---

<div align="center">

[← 이전: 프레임버퍼와 오프스크린](../buffers-textures-resources/05-framebuffer-offscreen.md) | [🏠 홈](../README.md) | [다음: WebGPU 명시적 파이프라인 →](./02-webgpu-explicit-pipeline.md)

</div>
