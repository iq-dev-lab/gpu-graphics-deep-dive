# Chapter 6.1. 프레임 예산 — 60fps = 16.6ms

> **🎯 핵심 질문**: 한 프레임을 그리는 데 주어진 시간은 정확히 얼마이며, 그 안에서 CPU와 GPU는 각각 어디에 시간을 쓰는가?

## 🔍 왜 이게 존재하는가

화면이 부드럽게 움직인다는 감각은 사실 디스플레이의 **수직 동기화(VSync)** 신호와 정확히 맞물려 있다. 60Hz 패널은 1초에 60번 새 프레임을 받아 그리고, 그 사이의 간격은 산술적으로 `1000ms / 60 = 16.666...ms`다. 한 프레임 안에 모든 작업—입력 처리, 레이아웃, 페인트, GPU 제출, 래스터, 합성, 디스플레이 출력—이 끝나야 다음 VSync에 맞춰 화면이 갱신된다. 단 한 번이라도 이 시간을 초과하면 디스플레이는 **이전 프레임을 한 번 더 보여준다(frame drop)**. 그게 사용자가 느끼는 "끊김(jank)"의 정체다.

프레임 예산이라는 개념이 필요한 이유는, 시간이 한정된 자원이라는 사실을 명시적으로 다루기 위해서다. "느리다"는 모호하지만 "GPU 5.2ms / CPU 9.8ms / 합계 15.0ms로 14.6ms 예산을 초과했다"는 정확하고 행동 가능하다.

| 리프레시 레이트 | 한 프레임 예산 | 실질 작업 가능 시간(VSync 마진 1ms 제외) |
|----|----|----|
| 60 Hz | 16.67 ms | ~15.6 ms |
| 90 Hz | 11.11 ms | ~10.1 ms |
| 120 Hz | 8.33 ms | ~7.3 ms |
| 144 Hz | 6.94 ms | ~5.9 ms |
| 240 Hz | 4.17 ms | ~3.2 ms |

여기서 잊지 말아야 할 것은 이 예산이 **CPU와 GPU의 합이 아니라 파이프라인 단계별 동시 진행 한도**라는 점이다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "프레임 시간만 보면 된다."** 많은 개발자가 Chrome DevTools의 "Frame: 14ms" 표시 하나만 보고 안심한다. 하지만 그 14ms 안에 CPU가 12ms 쓰고 GPU가 2ms 쓰는 경우와, CPU가 4ms이고 GPU가 10ms 쓰는 경우는 완전히 다른 병목이다. 전자는 메인 스레드의 자바스크립트를 줄여야 하고, 후자는 셰이더·픽셀 수를 줄여야 한다.

**오해 2: "FPS만 보면 된다."** 60fps이지만 jitter가 심한 경우(8ms→24ms→8ms→24ms) 평균은 16ms로 60fps처럼 보이지만 사용자는 매 프레임 끊김을 느낀다. **frame time 분포(p95, p99)**가 평균보다 훨씬 의미 있다.

**오해 3: "GPU는 항상 빠르다."** 모바일 GPU는 데스크톱의 1/10 성능에 발열·쓰로틀링까지 겪는다. iPhone 15 Pro의 GPU도 4K 텍스처 풀스크린 블러를 60fps로 처리할 수 없는 경우가 흔하다.

**오해 4: "GPU 시간 = 셰이더 시간"이라는 단순화.** GPU 시간에는 커맨드 디코딩, 상태 변경, 메모리 페치, 래스터화, depth/stencil 테스트, blend, 타일 해석/병합(TBDR) 모두가 포함된다.

## ✨ 올바른 이해와 사용

프레임 예산을 다룰 때는 다음 세 가지를 분리해서 측정한다.

1. **CPU 메인 스레드 시간**: 입력 처리, JS/Dart/Kotlin 실행, 레이아웃, 페인트 명령 빌드, 드로우콜 제출. Chrome `Performance` 탭의 "Main" 트랙, Android Studio의 `SystemTrace`.
2. **GPU 큐 시간**: 드라이버가 커맨드 버퍼를 검증·번역하고, GPU가 실제로 픽셀을 만드는 시간. WebGPU `timestamp-query`, RenderDoc, Xcode GPU Frame Capture로 측정.
3. **합성/디스플레이 시간**: 레이어를 합성하고 스왑체인에 제출하는 시간. Chrome `cc` 트랙, Android `SurfaceFlinger`.

이 셋은 **파이프라이닝**된다. CPU가 프레임 N+1을 준비하는 동안 GPU는 프레임 N을 그리고, 디스플레이는 프레임 N-1을 보여준다. 어느 단계든 16.6ms를 넘기는 순간 전체 파이프라인이 막힌다.

```
시간 →
CPU:   [N 준비 8ms ][N+1 준비 7ms][N+2 준비 9ms*초과]
GPU:                [N 그림 6ms ][N+1 그림 5ms  ][N+2 12ms*초과]
표시:                            [N 표시 ][N+1 표시 ][----- 드롭 -----][N+2]
```

## 🔬 내부 동작 원리

VSync 신호는 디스플레이 컨트롤러(DDIC)에서 발생한다. 60Hz일 때 16.67ms마다 신호가 떨어지고, OS의 `Choreographer`(Android), `CADisplayLink`(iOS), `requestAnimationFrame`(브라우저)이 이 신호에 콜백을 건다. 콜백 안에서 앱은 한 프레임 분량의 작업을 시작한다.

CPU가 끝나면 커맨드 버퍼를 GPU 드라이버에 제출한다. 드라이버는 검증·변환 후 GPU 큐에 넣는다. GPU는 순차적으로 처리하지만, 내부적으로는 수많은 셰이더 코어가 SIMD로 병렬 실행된다. 픽셀이 다 만들어지면 프레임버퍼가 디스플레이의 스캔아웃 대상이 된다. **그 시점이 다음 VSync보다 늦으면 한 프레임 드롭**이다.

모바일 TBDR(Tile-Based Deferred Rendering) GPU에서는 한 프레임이 **타일 단위 렌더링 → 타일 메모리에서 시스템 메모리로 복사(resolve)**까지 끝나야 한다. resolve 시간이 의외로 크고, MSAA를 켜면 더 늘어난다.

## 💻 실험으로 확인하기

Chrome에서 `chrome://tracing`을 열고 "Record" → "Frame Viewer" 카테고리를 선택, 한 프레임의 분해를 본다.

```
Main Thread     |▓▓▓ JS 4.2 ▓▓▓|▓▓ Style 1.1 ▓▓|▓ Layout 0.8 ▓|▓▓ Paint 2.1 ▓▓|
Compositor      |                              |▓ CC 1.4 ▓|
GPU Process     |                                      |▓▓▓ Raster 3.8 ▓▓▓|▓ Swap 0.6 ▓|
                0ms        4ms        8ms       12ms       16ms (VSync)
```

WebGPU에서는 `timestamp-query`로 GPU 시간을 직접 측정할 수 있다.

```javascript
const querySet = device.createQuerySet({ type: 'timestamp', count: 2 });
const encoder = device.createCommandEncoder();
const pass = encoder.beginRenderPass({
  colorAttachments: [...],
  timestampWrites: { querySet, beginningOfPassWriteIndex: 0, endOfPassWriteIndex: 1 }
});
// ... draw ...
pass.end();
encoder.resolveQuerySet(querySet, 0, 2, resolveBuffer, 0);
device.queue.submit([encoder.finish()]);
// readbackBuffer에서 BigUint64로 읽으면 나노초 단위 timestamp
const gpuTimeMs = Number(t1 - t0) / 1_000_000;
```

## ⚡ 성능 임팩트

같은 씬을 다양한 설정으로 측정한 예시(노트북 Intel Iris Xe + Chrome 120):

| 설정 | CPU 시간 | GPU 시간 | 총 프레임 시간 | 결과 |
|----|----|----|----|----|
| 1000 드로우콜 + 단순 셰이더 | 9.8 ms | 2.1 ms | 11.9 ms | 60fps OK |
| 1000 드로우콜 + 4K 텍스처 | 9.9 ms | 8.7 ms | 18.6 ms | **드롭** |
| 100 드로우콜(배칭) + 4K 텍스처 | 1.2 ms | 8.4 ms | 9.6 ms | 60fps OK |
| 100 드로우콜 + 4K + heavy blur | 1.3 ms | 21.5 ms | 22.8 ms | **드롭(GPU bound)** |
| 100 드로우콜 + 4K + heavy blur (1/2 해상도) | 1.3 ms | 6.1 ms | 7.4 ms | 60fps OK |

두 번째와 세 번째 행을 비교하면 동일한 GPU 작업량에서 **CPU 병목 제거만으로 18.6ms → 9.6ms로 9ms를 회수**했다.

## 🤔 트레이드오프

- **120fps 추구 vs 배터리**: 120Hz는 60Hz 대비 약 2배의 GPU 듀티 사이클, 모바일에서는 발열·배터리 비용이 크다. iOS의 ProMotion이 동적 리프레시를 쓰는 이유.
- **CPU/GPU 동시 활용 vs 단순성**: 비동기 컴퓨트 패스를 잘 짜면 GPU 유휴 시간을 활용할 수 있지만, 디버깅 복잡도가 폭증한다.
- **프레임 패싱(triple buffering) vs 입력 지연**: 버퍼를 늘리면 드롭은 줄지만 입력 → 화면 반영까지의 latency가 한 프레임 더 늘어난다. 게임에서 민감.
- **균일한 16ms vs 평균 12ms+spike 28ms**: 평균이 같아도 후자는 사용자가 명확히 끊김을 느낀다. p99 frame time을 KPI로 삼아야 한다.

## 📌 핵심 정리

- 60fps의 실질 예산은 16.67ms, 안전 마진 1ms를 빼면 **15.6ms**.
- 프레임 시간은 단일 숫자가 아니라 **CPU / GPU / 합성**의 파이프라인.
- 평균 FPS가 아니라 **p95, p99 frame time**이 jank의 진짜 지표.
- CPU bound인지 GPU bound인지를 먼저 가려야 최적화 방향이 결정된다.
- 120Hz·144Hz는 예산이 절반·절반 이하라 모바일에서는 전략적으로 선택해야 한다.

## 🤔 생각해볼 문제

1. 평균 14ms이지만 p99가 32ms인 앱과, 평균 16ms이지만 p99가 18ms인 앱 중 사용자가 더 부드럽다고 느끼는 쪽은 어디인가? 왜?
2. requestAnimationFrame 콜백 시작 시각과 실제 VSync 시각 사이에 갭이 있을 수 있다. 그 갭은 어디서 생기는가?
3. 같은 프레임 시간 16ms에서 CPU bound와 GPU bound를 가장 빠르게 구분할 수 있는 단일 실험은 무엇인가? (힌트: 해상도)
4. 모바일 ProMotion(120Hz 가변)이 게임에서는 60Hz로 잠기는 경우가 많다. 이유를 GPU 발열·전력 관점에서 설명해보자.

---

<div align="center">

[← 이전: 네이티브 대조](../webgl-to-webgpu/05-native-backend-mapping.md) | [🏠 홈](../README.md) | [다음: 드로우콜 비용 →](./02-draw-call-cost.md)

</div>
