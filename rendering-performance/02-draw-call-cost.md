# Chapter 6.2. 드로우콜 비용 — 배칭과 인스턴싱

> **🎯 핵심 질문**: 드로우콜 한 번이 왜 그렇게 비싸며, 1000개를 100개로 줄이면 무엇이 빨라지는가?

## 🔍 왜 이게 존재하는가

`gl.drawElements()` 한 줄은 사용자 입장에서 "삼각형 좀 그려"라는 단순한 명령처럼 보이지만, 그 뒤에서는 **사용자 공간(앱) → 드라이버 → 커널 → 하드웨어**까지 긴 여정이 일어난다. 드로우콜 비용을 안다는 것은 이 여정의 비용을 안다는 것이다.

UI 프레임워크가 "투명한 View 1000개를 그려라"라고 단순히 요청하더라도, 그 결과로 GPU에 1000번의 명령 제출이 일어난다면 CPU는 GPU에 일을 시키기도 전에 자기 시간 예산을 다 써버린다. **CPU bound 프레임의 가장 흔한 원인이 드로우콜 폭주**다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "드로우콜 비용은 GPU 시간이다."** 아니다. 대부분의 드로우콜 비용은 **CPU 측 드라이버 오버헤드**다. WebGL/OpenGL ES에서는 드라이버가 매 콜마다 상태를 검증·번역하고, Metal/Vulkan/D3D12에서도 PSO 바인딩·디스크립터 셋 설정·리소스 배리어를 매번 검사해야 한다.

**오해 2: "draw 1000번 = 그릴 게 1000개니까 어쩔 수 없다."** 같은 메시·머터리얼이면 **인스턴싱(`drawElementsInstanced`)**으로 단 한 번에 1000개를 그릴 수 있다.

**오해 3: "비용은 정점 수에 비례한다."** 정점 100개 메시 1000번 그리는 게, 정점 10만 개 메시 한 번 그리는 것보다 훨씬 비싸다. 비용의 주축은 콜 횟수다.

**오해 4: "Compose/SwiftUI는 알아서 배칭해준다."** 부분적으로만 사실이다. 다른 머터리얼·블렌드·클립·shader uniform이 섞이면 배칭은 깨진다. 모든 View가 자기만의 shadow elevation을 가지면 배칭 의미가 사라진다.

## ✨ 올바른 이해와 사용

드로우콜 비용 = `검증/번역 비용 + 상태 변경 비용 + 자원 바인딩 비용 + 실제 GPU 실행 시간`. 앞 세 가지가 보통 후자보다 훨씬 크다.

따라서 최적화 전략은:

1. **콜 개수 줄이기**: 배칭(같은 머터리얼 합치기), 인스턴싱(같은 메시 한 번에).
2. **상태 변경 줄이기**: shader/blend/depth/scissor를 같은 그룹끼리 정렬해 연속 호출.
3. **자원 바인딩 줄이기**: 텍스처 아틀라스, bindless 텍스처, uniform buffer object.
4. **드라이버 검증 비용 자체를 낮추기**: WebGPU·Vulkan·Metal의 사전 컴파일된 PSO 사용.

**인스턴싱 예시(WebGL2)**:

```javascript
// 1000개 따로 그리기 (CPU bound)
for (let i = 0; i < 1000; i++) {
  gl.uniform3fv(uPosLoc, positions[i]);
  gl.drawElements(gl.TRIANGLES, 36, gl.UNSIGNED_SHORT, 0);
}
// → 1000번의 uniform 업로드 + 1000번의 드라이버 검증

// 인스턴싱 (한 번에)
gl.bindBuffer(gl.ARRAY_BUFFER, instancePositionBuffer);
gl.vertexAttribDivisor(aInstancePosLoc, 1); // per-instance
gl.drawElementsInstanced(gl.TRIANGLES, 36, gl.UNSIGNED_SHORT, 0, 1000);
// → 단 1번의 콜
```

## 🔬 내부 동작 원리

드로우콜이 호출되면 다음이 일어난다:

```
앱 → drawElements()
  └─→ 드라이버: 현재 GL state 스냅샷 검증
       ├─ 셰이더 프로그램 링크 상태 확인
       ├─ 바인딩된 VAO/VBO/IBO 유효성
       ├─ 활성 텍스처 슬롯과 sampler 호환성
       └─ blend/depth/stencil state 변경 여부
  └─→ 커맨드 버퍼에 GPU 명령어로 변환 (수십~수백 명령어)
  └─→ (지연 제출) 커맨드 버퍼가 충분히 차면 커널로
  └─→ 커널 IOCTL → GPU 큐
  └─→ GPU: 디코딩 → 셰이더 디스패치 → 래스터 → 픽셀
```

WebGL은 매 콜마다 추가로 **메인 스레드 ↔ GPU 프로세스 IPC**가 일어난다. Chrome에서는 콜이 GPU process로 전송되어 ANGLE이 번역해 실제 GL/D3D11/Metal 호출로 바뀐다. 이 IPC가 콜당 수 µs를 더한다.

| 백엔드 | 드로우콜당 CPU 비용 (대략) |
|----|----|
| WebGL1 / ES2 | 10~50 µs |
| WebGL2 / ES3 | 8~30 µs |
| WebGPU / Vulkan / Metal | 1~5 µs |
| Vulkan + 사전 빌드 커맨드 버퍼 | 0.3~1 µs |

1000개 콜이면 WebGL에서 **10~50ms**, WebGPU에서 **1~5ms**. 같은 일에 10배 차이가 난다.

## 💻 실험으로 확인하기

같은 큐브 N개를 그리는 마이크로 벤치마크(Chrome 120, M1 MacBook):

```
N=100   직접 그리기   CPU 0.8ms  GPU 0.2ms
N=1000  직접 그리기   CPU 7.9ms  GPU 1.1ms   ← CPU bound 시작
N=5000  직접 그리기   CPU 39ms   GPU 3.2ms   ← 명백한 CPU bound
N=5000  인스턴싱     CPU 0.4ms  GPU 3.4ms   ← GPU bound로 전환
N=50000 인스턴싱     CPU 0.5ms  GPU 14ms    ← GPU 한계
```

**CPU vs GPU bound 판별 트릭**:

1. **해상도를 1/4로 줄여본다**. GPU 시간이 비례해 줄면 GPU bound. 안 줄면 CPU bound.
2. **셰이더를 무한 단순화**(평탄 색으로). 시간 안 줄면 CPU bound.
3. **드로우콜을 더미로 늘려본다**. 시간이 비례해 늘면 CPU bound 임계 근처.

Chrome tracing에서 본 모습:

```
드로우콜 1000개 (배칭 전)
GPU Main      |▓ JS 0.4 ▓|▓▓▓▓▓ drawElements x1000 (7.8ms) ▓▓▓▓▓|▓ Composite 1.2 ▓|
GPU Process                                          |▓▓ Raster 2.1 ▓▓|

인스턴싱 후
GPU Main      |▓ JS 0.4 ▓|▓ drawInstanced 0.3 ▓|▓ Composite 1.2 ▓|
GPU Process                |▓▓ Raster 2.1 ▓▓|
                          ← CPU 7.5ms 회수, 다음 작업 가능
```

## ⚡ 성능 임팩트

UI 프레임워크별 실측 사례:

| 사례 | Before | After | 개선 |
|----|----|----|----|
| 리스트 1000행, 각 행 다른 shadow elevation | 14.2 ms CPU | (elevation 통일) 3.1 ms | 4.5x |
| Compose `LazyColumn` recompose 폭증 | 22 ms | `key()` + immutable params | 6 ms |
| Three.js 파티클 5000개, 매 콜 uniform | 18 ms CPU | 인스턴싱 | 0.8 ms CPU |
| Flutter 1000 `Container` with `BoxShadow` | 16 ms (드롭) | `RepaintBoundary` + 캐시 | 8 ms |
| WebGPU 100개 PSO 매 프레임 다시 만들기 | 11 ms | PSO 캐시 | 1.2 ms |

## 🤔 트레이드오프

- **배칭 vs 컬링**: 다 합쳐서 한 번에 그리면 화면 밖 객체도 GPU가 처리한다(쉐이더는 일찍 끝내지만 정점 변환 비용은 듬). frustum culling과 배칭의 균형 필요.
- **인스턴싱 vs 유연성**: 인스턴스마다 다른 셰이더 분기를 넣으면 인스턴싱 이점이 사라지고 GPU divergence가 생긴다.
- **텍스처 아틀라스 vs mipmap**: 아틀라스로 묶으면 콜은 줄지만 mipmap edge bleeding이 생긴다. padding 필요.
- **사전 빌드 커맨드 버퍼 vs 동적 씬**: Vulkan secondary command buffer를 미리 만들면 콜 비용 0에 가깝지만, 씬이 바뀔 때마다 다시 빌드해야 한다.

## 📌 핵심 정리

- 드로우콜 비용의 본질은 **CPU 측 드라이버 오버헤드**이지 GPU 작업이 아니다.
- WebGL은 콜당 10~50µs, WebGPU/네이티브는 1~5µs로 **10배 차이**.
- `drawElementsInstanced`는 1000개 객체를 1번 콜로 줄여 CPU 시간을 거의 0으로 만든다.
- **상태 변경(blend, shader, texture binding)** 자체가 비용이므로 같은 머터리얼끼리 정렬해 호출한다.
- CPU/GPU bound 판별은 **해상도 1/4 실험**이 가장 빠르다.

## 🤔 생각해볼 문제

1. Compose에서 같은 `Button`을 1000개 띄웠는데 jank가 난다. 드로우콜 관점에서 어디부터 의심해야 할까?
2. WebGPU의 PSO 사전 컴파일이 D3D11의 dynamic state보다 빠른 이유를 3줄로 설명해보자.
3. 인스턴싱이 무력화되는 패턴 3가지를 제시해보자(힌트: 머터리얼, 클립, blend).
4. 배칭을 너무 적극적으로 하면 오히려 GPU가 손해 보는 경우가 있다. 어떤 상황인가?

---

<div align="center">

[← 이전: 프레임 예산](./01-frame-budget.md) | [🏠 홈](../README.md) | [다음: Overdraw →](./03-overdraw.md)

</div>
