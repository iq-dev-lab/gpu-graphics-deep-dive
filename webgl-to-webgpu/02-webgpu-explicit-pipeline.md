# Chapter 5.2. WebGPU의 등장 — 명시적 파이프라인

> **🎯 핵심 질문**: WebGPU는 왜 `GPURenderPipeline`이라는 거대한 객체를 미리 만들게 강제하는가? 이 "굳히기"가 모던 GPU에서 어떻게 성능이 되는가?

## 🔍 왜 이게 존재하는가

WebGPU는 Vulkan(Khronos), Metal(Apple), D3D12(Microsoft)라는 세 개의 모던 명시적 그래픽스 API를 웹에 추상화한 결과물이다. 이 세 API의 공통점은 OpenGL의 전역 상태 머신을 버리고 **"상태를 미리 결합해서 불변(immutable) 객체로 굳혀라"** 는 패러다임으로 전환했다는 것이다.

왜 그랬을까? 모던 GPU는 셰이더 코드와 파이프라인 상태(블렌딩, 컬링, 깊이 테스트, 정점 레이아웃 등)가 **하나의 GPU 마이크로코드**로 컴파일된다. OpenGL은 드로우콜 직전에 상태를 모아서 이 마이크로코드를 추론해 만들어야 했다(드라이버가 이걸 캐시하긴 한다). 반면 모던 API는 "어차피 같이 묶여 컴파일될 거면 API 사용자가 미리 다 정해서 한 번에 객체로 만들어라"고 강제한다.

이 객체가 `GPURenderPipeline`이다. 셰이더, 정점 레이아웃, 블렌딩, 컬링, 깊이/스텐실, 출력 포맷이 모두 하나의 불변 객체에 박힌다. 그리고 자원 바인딩 구조도 `GPUBindGroupLayout`이라는 별도 객체로 미리 선언한다. **드라이버가 추론할 일이 사라진다.** 드로우 시점에는 그냥 "이 파이프라인 써, 이 바인드 그룹 써, 그려" 세 줄이면 끝이다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "WebGPU는 그냥 WebGL의 신버전이고 API만 좀 다르겠지."**

API 모양이 비슷해 보여도 멘탈 모델이 완전히 다르다. WebGL은 "상태를 바꾸고 그린다", WebGPU는 "미리 굳혀둔 객체를 골라 그린다". 후자는 처음에 파이프라인 객체 생성이 비싸지만(수 밀리초), 한번 만들면 드로우는 거의 공짜다.

**오해 2: "파이프라인을 매 프레임 만들면 되겠네."**

절대 안 된다. `device.createRenderPipeline()`은 GPU 측 셰이더 컴파일과 머신 코드 생성을 동반한다. 데스크톱에서 1~10ms, 모바일에서 더 길다. 프레임 안에서 만들면 즉시 끊긴다. 파이프라인은 **앱 시작 시 또는 자산 로드 시 미리** 만들어야 한다.

**오해 3: "BindGroupLayout이 BindGroup이랑 비슷하니까 매번 만들어도 되겠지."**

`GPUBindGroupLayout`은 "이 자원 슬롯에 어떤 종류(uniform buffer, texture, sampler)가 들어올지의 스키마"이고, `GPUBindGroup`은 "실제 자원의 묶음"이다. 레이아웃은 파이프라인 생성 시 한 번 만들고 재사용한다. 바인드 그룹은 자주 만들어도 되지만(레이아웃 검증이 가벼움), 그래도 가능하면 자원별로 미리 만들어두는 게 좋다.

**오해 4: "WebGPU는 빠르니까 그냥 WebGL 코드를 직역하면 된다."**

직역하면 오히려 더 느릴 수 있다. WebGPU의 성능은 "파이프라인을 미리 만들고, 같은 파이프라인의 드로우를 묶고, 멀티스레드로 인코딩한다"는 사용 패턴에서 나온다. WebGL 패턴 그대로 옮기면 객체 생성 비용만 추가된다.

## ✨ 올바른 이해와 사용

같은 작업(삼각형 그리기)을 WebGL과 WebGPU로 비교해보자.

**WebGL 방식**:
```javascript
const gl = canvas.getContext('webgl2');
const program = createProgram(gl, vsSource, fsSource); // 셰이더 컴파일
const vbo = createBuffer(gl, vertexData);

// 매 프레임마다 호출
function render() {
    gl.clearColor(0, 0, 0, 1);
    gl.clear(gl.COLOR_BUFFER_BIT);
    gl.useProgram(program);             // 상태 변경 1
    gl.bindBuffer(gl.ARRAY_BUFFER, vbo);// 상태 변경 2
    gl.vertexAttribPointer(0, 3, gl.FLOAT, false, 0, 0); // 상태 변경 3
    gl.enableVertexAttribArray(0);       // 상태 변경 4
    gl.drawArrays(gl.TRIANGLES, 0, 3);
}
```

**WebGPU 방식**:
```javascript
const adapter = await navigator.gpu.requestAdapter();
const device = await adapter.requestDevice();

// 초기화: 한 번만 실행
const pipeline = device.createRenderPipeline({
    layout: 'auto',
    vertex: {
        module: device.createShaderModule({ code: vsWGSL }),
        entryPoint: 'main',
        buffers: [{
            arrayStride: 12,
            attributes: [{ shaderLocation: 0, offset: 0, format: 'float32x3' }],
        }],
    },
    fragment: {
        module: device.createShaderModule({ code: fsWGSL }),
        entryPoint: 'main',
        targets: [{ format: 'bgra8unorm' }],
    },
    primitive: { topology: 'triangle-list' },
});

const vertexBuffer = device.createBuffer({
    size: vertexData.byteLength,
    usage: GPUBufferUsage.VERTEX | GPUBufferUsage.COPY_DST,
});
device.queue.writeBuffer(vertexBuffer, 0, vertexData);

// 매 프레임마다 호출 — 드로우 자체는 단순함
function render() {
    const encoder = device.createCommandEncoder();
    const pass = encoder.beginRenderPass({
        colorAttachments: [{
            view: context.getCurrentTexture().createView(),
            clearValue: { r: 0, g: 0, b: 0, a: 1 },
            loadOp: 'clear', storeOp: 'store',
        }],
    });
    pass.setPipeline(pipeline);          // 단순 선택
    pass.setVertexBuffer(0, vertexBuffer);
    pass.draw(3);
    pass.end();
    device.queue.submit([encoder.finish()]);
}
```

핵심은 **WebGPU의 초기화가 길고, 프레임당 작업이 짧다**는 것이다. 그리고 초기화에 들어간 "정점 레이아웃, 셰이더 entry point, 컬러 타겟 포맷, primitive topology"는 모두 파이프라인에 박혀 불변이다.

## 🔬 내부 동작 원리

`createRenderPipeline()` 호출 시 내부에서 일어나는 일:

```
device.createRenderPipeline({...})
    ↓
[1] WGSL 셰이더 파싱 및 검증
[2] 셰이더 → 백엔드 IR 변환
    - macOS: WGSL → MSL (Metal Shading Language)
    - Windows: WGSL → HLSL → DXIL
    - Linux: WGSL → SPIR-V
[3] 백엔드 드라이버에 파이프라인 생성 요청
    - Metal: MTLRenderPipelineState
    - D3D12: ID3D12PipelineState
    - Vulkan: VkPipeline
[4] 드라이버가 GPU 마이크로코드 컴파일
    - 셰이더 + 정점 레이아웃 + 블렌딩 + 깊이 테스트
      가 모두 결합된 단일 실행 단위로 생성
[5] 파이프라인 객체 핸들 반환
```

이 과정이 비용이 크다. 데스크톱에서 단순 파이프라인 1~5ms, 복잡한 셰이더는 수십 ms. 모바일은 2~3배. 하지만 **한 번 만들면 끝**이다. 드로우 시점의 `setPipeline()`은 그저 "이 핸들 써"라는 GPU 명령어 한 줄로 인코딩된다.

`GPUBindGroupLayout`도 비슷한 역할을 한다. "binding 0은 uniform buffer, binding 1은 sampled texture, binding 2는 sampler"라는 슬롯 구조를 미리 선언한다. 드라이버는 이 레이아웃 정보로 GPU 측 디스크립터 테이블(descriptor table)을 미리 형태 잡아둘 수 있다.

```javascript
const bindGroupLayout = device.createBindGroupLayout({
    entries: [
        { binding: 0, visibility: GPUShaderStage.VERTEX, buffer: { type: 'uniform' } },
        { binding: 1, visibility: GPUShaderStage.FRAGMENT, texture: {} },
        { binding: 2, visibility: GPUShaderStage.FRAGMENT, sampler: {} },
    ],
});

const bindGroup = device.createBindGroup({
    layout: bindGroupLayout,
    entries: [
        { binding: 0, resource: { buffer: uniformBuffer } },
        { binding: 1, resource: texture.createView() },
        { binding: 2, resource: sampler },
    ],
});
```

드로우 시점에는 `pass.setBindGroup(0, bindGroup)` 한 줄로 세 개의 자원을 한꺼번에 묶는다. WebGL이라면 `bindBuffer`, `bindTexture`, `activeTexture`를 따로 호출했을 것이다.

## 💻 실험으로 확인하기

```javascript
// 실험: 파이프라인 사전 생성 vs 매 프레임 생성
async function benchmark() {
    const adapter = await navigator.gpu.requestAdapter();
    const device = await adapter.requestDevice();

    // 케이스 A: 매 프레임 파이프라인 재생성 (잘못된 예)
    const t0 = performance.now();
    for (let frame = 0; frame < 60; frame++) {
        const pipeline = device.createRenderPipeline(pipelineDesc);
        encodeAndSubmit(pipeline);
        await device.queue.onSubmittedWorkDone();
    }
    console.log(`재생성: ${performance.now() - t0}ms`); // 수백 ms

    // 케이스 B: 파이프라인 사전 생성 (올바른 예)
    const pipeline = device.createRenderPipeline(pipelineDesc);
    const t1 = performance.now();
    for (let frame = 0; frame < 60; frame++) {
        encodeAndSubmit(pipeline);
        await device.queue.onSubmittedWorkDone();
    }
    console.log(`사전 생성: ${performance.now() - t1}ms`); // 수십 ms
}
```

또 다른 실험: 같은 셰이더의 파이프라인을 변형(블렌딩 모드만 바꿔서) 100개 만들어 보면 첫 호출 후 어느 정도 캐시되는지, 또는 셰이더 모듈을 공유해도 파이프라인은 별도로 컴파일되는지 확인할 수 있다. Chrome DevTools의 Performance 탭에서 "GPU Pipeline Creation" 마커를 추적하면 비용을 직접 볼 수 있다.

## ⚡ 성능 임팩트

WebGL과 WebGPU의 드로우콜당 CPU 비용 비교 (M1 Mac, 같은 작업 기준):

| 작업 | WebGL | WebGPU | 비율 |
|---|---|---|---|
| 파이프라인 변경 (`useProgram`/`setPipeline`) | 30–80 μs | 1–3 μs | 약 25배 |
| 버퍼 바인딩 | 5–10 μs | 0.5–1 μs | 약 10배 |
| 텍스처 바인딩 | 10–20 μs | (bind group 일부) 0.5 μs | 약 20배 |
| 드로우콜 | 20–40 μs | 1–2 μs | 약 20배 |
| 1000 드로우콜 총합 | 20–40 ms | 2–4 ms | **약 10배** |

WebGPU의 성능은 "드라이버가 추론할 일이 없어서" 나온다. 모든 게 미리 정해져 있으므로 검증과 파이프라인 빌드 단계가 사라진다.

추가로, 멀티스레드 커맨드 인코딩이 가능하다(다음 장에서 다룸). 워커 스레드에서 커맨드 버퍼를 만들고 메인 스레드는 제출만 하면, CPU 측 인코딩 비용이 코어 수만큼 분산된다.

## 🤔 트레이드오프

장점:
- 드로우콜당 CPU 비용이 10~20배 적다.
- 멀티스레드 인코딩 가능.
- 컴퓨트 셰이더 정식 지원.
- 모던 GPU 기능(스토리지 텍스처, 간접 드로우 등) 접근.

단점:
- API가 훨씬 장황하다(verbose). 삼각형 하나 그리는 데 100줄.
- 파이프라인 사전 생성 전략을 짜야 한다(asset pipeline 단계에 통합).
- 셰이더 언어가 WGSL이라 GLSL 자산 마이그레이션 비용이 있다.
- 브라우저 지원이 아직 100%가 아니다(2024년 기준 Chrome/Edge 출시, Firefox/Safari 진행 중, 2026년 현재 대부분 안정 지원).

언제 WebGL을 쓰고 언제 WebGPU를 쓰는가?
- 간단한 데이터 시각화, 단순 2D/3D: WebGL이 여전히 합리적.
- 수천 개 드로우콜, 컴퓨트 의존, 고품질 3D: WebGPU.
- 모바일 GPU의 마지막 한 방울까지: WebGPU(특히 Apple GPU에서 효과 큼).

## 📌 핵심 정리

- WebGPU는 Vulkan/Metal/D3D12를 웹에 추상화한 모던 명시적 API다.
- 핵심 패러다임: **상태를 미리 굳혀서 불변 객체로 만든다**(`GPURenderPipeline`, `GPUBindGroupLayout`).
- 파이프라인 객체 = 셰이더 + 정점 레이아웃 + 블렌딩 + 깊이/스텐실 + 출력 포맷이 결합된 GPU 마이크로코드 단위.
- 생성은 비싸지만(ms 단위) 사용은 거의 공짜(μs 단위).
- 드라이버가 추론할 일이 없으므로 드로우콜 CPU 비용이 WebGL의 1/10~1/20.
- 파이프라인은 반드시 **앱 초기화 또는 자산 로드 시 미리** 생성한다.

## 🤔 생각해볼 문제

1. 왜 파이프라인 객체가 출력 포맷(`targets: [{ format: 'bgra8unorm' }]`)까지 미리 알아야 하는가? 같은 셰이더라도 포맷이 다르면 별도 파이프라인이 필요한 이유는?
2. `layout: 'auto'`와 명시적 `pipelineLayout` 사용의 차이는? 대규모 앱에서 어느 쪽이 유리한가?
3. SwiftUI/Jetpack Compose는 매 프레임 트리를 다시 만드는데, 만약 WebGPU 같은 명시적 모델 위에 올라간다면 어떻게 파이프라인 캐시를 설계해야 할까?
4. 파이프라인 객체가 불변이라면, 사용자가 런타임에 블렌딩 모드를 토글하는 UI는 어떻게 구현해야 하는가?
5. 셰이더 변형(shader variant) 폭발 문제(같은 셰이더의 macro 조합이 수백 개) — WebGPU 환경에서 어떻게 관리해야 하는가?

---

<div align="center">

[← 이전: WebGL 상태 머신 모델](./01-webgl-state-machine.md) | [🏠 홈](../README.md) | [다음: 명령 제출 모델 →](./03-command-submission-model.md)

</div>
