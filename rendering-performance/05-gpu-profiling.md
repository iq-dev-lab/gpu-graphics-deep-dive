# Chapter 6.5. GPU 프로파일링 — Tracing과 Timestamp Query

> **🎯 핵심 질문**: GPU 시간을 어떻게 정확히 측정하고, 어느 패스가 느린지 어떻게 짚어내는가?

## 🔍 왜 이게 존재하는가

CPU는 `performance.now()` 한 줄로 "코드의 이 줄에서 저 줄까지 몇 ms"를 잴 수 있지만, GPU는 다르다. GPU 명령은 **비동기 큐**에 들어가고, 호스트 코드가 `gl.drawElements()`를 호출한 시점과 GPU가 실제로 그것을 실행한 시점은 다르다. CPU 시계로는 GPU 작업 시간을 잴 수 없다.

GPU 시간 측정의 정석은 **GPU 자체 시계의 timestamp**를 사용하는 것이다. WebGPU의 `timestamp-query`, OpenGL의 `GL_TIME_ELAPSED`, Vulkan/D3D12의 timestamp query. 이 도구들이 없으면 "느리다"는 짐작에서 벗어날 수 없다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "`performance.now()`로 `gl.drawX()` 앞뒤를 재면 된다."** 안 된다. GPU 작업은 비동기로 큐에 들어갈 뿐, 측정값은 큐 추가 시간이지 실행 시간이 아니다.

**오해 2: "`gl.finish()` 호출 후 측정하면 된다."** 측정은 되지만 파이프라인이 강제 동기화되어 결과 자체가 왜곡된다(전체 GPU 비활성화).

**오해 3: "Chrome Performance 탭의 'GPU' 트랙이 GPU 시간이다."** 부분적으로만 그렇다. 그 트랙은 **GPU process의 CPU 시간**(드라이버 + 합성기 + IPC)이지 GPU 하드웨어 시간이 아니다. 진짜 GPU 시간은 `chrome://tracing`의 `gpu.target_duration` 또는 `RenderDoc`에서.

**오해 4: "한 번 측정하면 끝이다."** GPU는 발열·전력 정책으로 클럭이 변동된다. **여러 프레임 평균과 분포**를 봐야 한다.

## ✨ 올바른 이해와 사용

GPU 프로파일링은 세 단계로 접근한다:

1. **Tracing**: 한 프레임 안에서 어느 단계가 얼마나 걸리는지 시간선으로 본다. `chrome://tracing`, Android Systrace, Xcode Instruments.
2. **Per-pass timestamp query**: 패스 단위로 정밀한 GPU 시간 측정. WebGPU `timestamp-query`, Vulkan `vkCmdWriteTimestamp`.
3. **Frame capture**: 한 프레임의 모든 GPU 호출·자원 상태를 캡처해 사후 분석. RenderDoc, Xcode GPU Frame Capture, Chrome WebGPU Inspector.

```javascript
// WebGPU timestamp-query: 패스별 측정
const device = await adapter.requestDevice({
  requiredFeatures: ['timestamp-query']
});
const querySet = device.createQuerySet({ type: 'timestamp', count: 8 });
const resolveBuffer = device.createBuffer({
  size: 8 * 8,
  usage: GPUBufferUsage.QUERY_RESOLVE | GPUBufferUsage.COPY_SRC
});
const readBuffer = device.createBuffer({
  size: 8 * 8,
  usage: GPUBufferUsage.COPY_DST | GPUBufferUsage.MAP_READ
});

const enc = device.createCommandEncoder();
const passA = enc.beginRenderPass({
  colorAttachments: [...],
  timestampWrites: { querySet, beginningOfPassWriteIndex: 0, endOfPassWriteIndex: 1 }
});
// ... pass A draw calls ...
passA.end();

const passB = enc.beginRenderPass({
  colorAttachments: [...],
  timestampWrites: { querySet, beginningOfPassWriteIndex: 2, endOfPassWriteIndex: 3 }
});
// ... pass B draw calls ...
passB.end();

enc.resolveQuerySet(querySet, 0, 4, resolveBuffer, 0);
enc.copyBufferToBuffer(resolveBuffer, 0, readBuffer, 0, 32);
device.queue.submit([enc.finish()]);

await readBuffer.mapAsync(GPUMapMode.READ);
const times = new BigUint64Array(readBuffer.getMappedRange());
const passAMs = Number(times[1] - times[0]) / 1_000_000;
const passBMs = Number(times[3] - times[2]) / 1_000_000;
console.log(`Pass A: ${passAMs.toFixed(2)}ms, Pass B: ${passBMs.toFixed(2)}ms`);
readBuffer.unmap();
```

## 🔬 내부 동작 원리

`chrome://tracing` 카테고리:

| 카테고리 | 내용 |
|----|----|
| `blink` | 메인 스레드(JS, style, layout, paint command build) |
| `cc` | Compositor 스레드(레이어 트리 만들기, 타일 관리) |
| `gpu` | GPU process(드라이버 호출, IPC, GL/Metal 명령 변환) |
| `viz` | Viz(SurfaceFlinger 비슷한 합성기), DisplayCompositor |
| `disabled-by-default-gpu.service` | GPU 하드웨어 timing 정보(켜야 보임) |

한 프레임을 본 모습:

```
타임라인 (16ms VSync 간격)
───────────────────────────────────────────────────────
blink   |▓▓▓ JS 3.2ms ▓▓▓|▓ Style 0.8 ▓|▓ Layout 0.7 ▓|▓▓ Paint 1.4 ▓▓|
cc      |                                              |▓ Activate 0.3 ▓|
gpu     |                                                |▓▓ Raster 2.8 ▓▓|▓ Swap 0.4 ▓|
viz     |                                                                 |▓ Composite 0.6 ▓|
───────────────────────────────────────────────────────
0ms     2     4     6     8     10    12    14   16ms
```

오래 걸리는 블록을 찾으면 그 단계가 병목이다. **연속된 블록이 16ms를 넘기는 곳**이 jank 원인.

## 💻 실험으로 확인하기

**실험 1: chrome://tracing 한 프레임 분해**

1. `chrome://tracing` 접속 → `Record`
2. `Edit categories` → `gpu`, `cc`, `blink`, `disabled-by-default-gpu.service` 체크
3. 5초 녹화 → `Stop`
4. 한 프레임 영역 줌인 → 어느 카테고리가 길게 보이는지 확인

**실험 2: WebGPU pass별 시간**

```javascript
// 카드 100장 그리기 / blur 풀스크린 / 합성
const labels = ['cards', 'blur', 'compose'];
// timestampWrites 인덱스 0~1, 2~3, 4~5

// 결과 예시
// cards:   0.4 ms
// blur:    7.8 ms  ← 병목!
// compose: 0.3 ms
```

**실험 3: 안드로이드 Systrace**

```bash
python systrace.py -t 5 -o trace.html gfx view wm sched freq
# 결과를 chrome://tracing에서 열어 Choreographer 갭(=드롭 프레임) 확인
```

**실험 4: Xcode "Capture GPU Frame"**

Metal 앱의 한 프레임 통째 캡처. 각 인코더·드로우콜의 **Tile time, ALU time, Texture time** 분해를 본다.

**실험 5: 셰이더 컴파일 jank 추적**

```
[gpu]  WGSL compile (1.2ms)
[gpu]  Pipeline compile (8.3ms)  ← 첫 프레임 spike의 원인
[gpu]  Draw 0.2ms
```

PSO를 미리 워밍업하지 않으면 첫 등장 시 컴파일이 큐에 끼어들어 spike를 만든다.

## ⚡ 성능 임팩트

**프로파일링 활용 사례**:

| 발견 (도구) | 추정 원인 | 실제 원인 | 수정 후 |
|----|----|----|----|
| 한 프레임 24ms (chrome tracing) | "JS가 무겁다" | GPU raster 16ms | 셰이더 단순화 → 9ms |
| Compose recompose 12회/프레임 (Layout Inspector) | "GPU 문제" | recomposition 폭주 | `derivedStateOf` → 1회 |
| 스크롤 첫 30프레임 spike (Systrace) | "초기화" | SkSL 셰이더 컴파일 | 워밍업 단계 추가 |
| WebGPU timestamp: blur 7.8ms | "셰이더 복잡" | 4K 텍스처 대역폭 | 1/2 해상도 → 2.1ms |
| Xcode tile time 11ms | "fragment shader" | MSAA 4x resolve | storeOp dontcare → 4ms |

## 🤔 트레이드오프

- **Timestamp query 정밀도 vs 오버헤드**: query 자체가 비용. WebGPU에서 패스마다 query를 다 켜면 1~2% 추가 GPU 부하.
- **Tracing 데이터 크기 vs 분석 가능성**: `disabled-by-default-gpu.service`를 모두 켜면 trace 파일이 수백 MB가 된다.
- **Frame capture vs 실시간**: RenderDoc 캡처는 GPU 동기화를 강제해 실시간 성능을 왜곡한다. 캡처값을 절대 시간으로 신뢰하지 말 것.
- **다양한 기기 vs 단일 기준**: M1 Mac에서 1ms인 패스가 Android Adreno에서 8ms일 수 있다. 타겟 기기에서 측정 필수.

## 📌 핵심 정리

- CPU 시계로는 GPU 시간을 못 잰다. **GPU timestamp query**가 정답.
- `chrome://tracing`의 `blink/cc/gpu/viz` 분리해 보면 어느 단계가 병목인지 보인다.
- WebGPU `timestamp-query` feature는 패스별 시간을 ms 단위로 정확히 측정.
- 셰이더 컴파일 jank는 trace에서만 보인다(런타임 코드로는 잡기 어렵다).
- 발열·쓰로틀링 때문에 **여러 프레임 분포로 봐야**지 한 번의 숫자는 믿을 수 없다.

## 🤔 생각해볼 문제

1. Chrome Performance 탭의 "GPU" 트랙이 5ms인데 실제 GPU timestamp는 12ms로 나왔다. 이 차이는 어디서 오나?
2. WebGPU `timestamp-query`가 모든 환경에서 지원되지 않는 이유는 무엇이며, fallback 전략은?
3. RenderDoc 캡처가 실제 프레임 시간을 왜곡한다고 했다. 어떤 측면이 정확하고 어떤 측면이 부정확한가?
4. 첫 30프레임이 느린 SkSL 컴파일 jank를 출시 빌드에서 잡으려면, 어떤 워밍업 절차가 필요한가?

---

<div align="center">

[← 이전: 대역폭 병목](./04-bandwidth-bottleneck.md) | [🏠 홈](../README.md) | [다음: Jank 진단 →](./06-jank-diagnosis.md)

</div>
