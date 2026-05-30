# Chapter 4.2. 유니폼 / 스토리지 버퍼 — UBO·SSBO

> **🎯 핵심 질문**: 셰이더에서 `vec3 + float` 구조체를 쓰면 왜 16바이트로 부풀려질까? UBO와 SSBO는 같은 일을 하는 것 같은데 왜 둘 다 존재하는가? 매 프레임 CPU에서 변하는 행렬을 GPU로 보낼 때, writeBuffer 한 번이 정말 PCIe 1MB 전송으로 이어지는가?

## 🔍 왜 이게 존재하는가

정점 버퍼(VBO)는 "정점마다 다른 데이터"를 담는다. 그러나 화면 전체가 공유하는 값들 — 카메라 행렬, 광원 위치, 시간, 해상도 — 은 정점마다 보낼 필요가 없다. 모든 호출에 한 번씩 전달되는 **상수 같은 값**이다. 이를 위해 존재하는 것이 **Uniform Buffer Object (UBO)**다.

UBO는 빠르고 작다. GPU 쪽에서 보통 **상수 캐시(constant cache)**라는 전용 빠른 메모리에 매핑된다. 그러나 크기 제한이 엄격하다 — WebGPU 표준은 **64KB**, 모바일 일부는 16KB까지만 보장된다. 1만 개 인스턴스의 변환 행렬(인스턴스당 64B) = 640KB는 UBO에 들어가지 않는다.

그래서 더 큰 데이터, 또는 셰이더가 **읽고 쓰는** 데이터를 위해 **Shader Storage Buffer Object (SSBO)** — WebGPU에서는 `storage buffer` — 가 만들어졌다. SSBO는 보통 **수백 MB까지 허용**되고, 컴퓨트 셰이더가 자유롭게 read/write 할 수 있다. 대신 캐시가 일반 메모리이므로 UBO보다 느리다.

UI 관점에서 보면 React 컴포넌트 트리가 매 프레임 수십~수백 개의 트랜스폼·색상·투명도를 업데이트할 때, 이 값들은 모두 UBO 또는 SSBO를 통해 GPU에 도달한다. 잘못된 패턴 하나가 **매 프레임 수 MB의 PCIe 전송**을 만들어내고, 그것이 곧 jank의 원인이다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "UBO랑 SSBO랑 그냥 크기 차이밖에 없다."**
크기뿐 아니라 **메모리 경로**가 다르다. UBO는 모든 셰이더 invocation이 같은 값을 읽는다는 가정 아래 broadcast 최적화가 걸린다. SSBO는 invocation별 다른 값을 읽을 수 있다는 전제로 일반 메모리 경로를 탄다 → UBO가 5~10배 빠를 수 있다.

**오해 2: "구조체에 vec3 넣어도 12B만 차지하겠지."**
**std140 정렬 규칙**에서 `vec3`는 **16B로 정렬**된다. `{ vec3 a; float b; }`는 16B가 아니라 16B + 4B + (12B 패딩) = 32B로 부풀 수 있다. 잘못 정의하면 메모리가 1.5~2배 낭비되고, 더 나쁘게는 셰이더가 잘못된 위치를 읽어 화면이 깨진다.

**오해 3: "매 프레임 writeBuffer로 데이터 보내면 그만이지."**
`writeBuffer(buffer, 0, data)` 호출은 다음을 동반한다:
1. 스테이징 버퍼 할당 또는 매핑
2. CPU → 스테이징 memcpy
3. 명령 큐에 transfer 명령 enqueue
4. GPU의 copy 엔진이 PCIe로 전송 (1MB ≈ 30~60μs)

1MB 행렬 데이터를 매 프레임 보내면 60fps 기준 60MB/s. PCIe 4.0 32GB/s 대비 작아 보이지만, **copy queue가 graphics queue와 동기화**되면 stall이 발생한다.

**오해 4: "동적 UBO를 매번 새로 만들면 깔끔하지."**
새 버퍼는 새 fence, 새 추적이 필요하다. **링 버퍼 + dynamic offset** 패턴으로 한 버퍼를 잘게 나눠 쓰는 것이 표준이다.

## ✨ 올바른 이해와 사용

### std140 정렬 규칙 (UBO 기본)

```
타입       크기   정렬
scalar     4B    4B
vec2       8B    8B
vec3       12B   16B  ← 함정!
vec4       16B   16B
mat4       64B   16B  (vec4×4)
array      ?     16B  (각 원소가 16B로 정렬)
struct     ?     16B
```

예시: `struct Foo { vec3 a; float b; vec2 c; }`

```
바이트:  0    12   16   20   24   28   32
         [v3 a    ][pad][f b][v2 c    ][pad]
         <-- 16B -->    <----- 16B ----->

총 크기: 32B (사용 24B, 패딩 8B)
```

`vec3 a` 직후의 `float b`는 운 좋게 16B 경계에 떨어지면 패딩 없이 붙는다 → `vec3 + float` 조합은 흔한 최적화 패턴이다.

### std430 정렬 규칙 (SSBO 기본)

std430은 std140의 "array/struct 원소가 16B로 패딩"되는 규칙을 완화한다. `float[]` 배열이 std140에서는 원소당 16B, std430에서는 4B로 빽빽하게 들어간다.

```
float arr[4]:
std140: [f][p][p][p][f][p][p][p][f][p][p][p][f][p][p][p]  = 64B
std430: [f][f][f][f]                                       = 16B
```

**4배 메모리 차이**. 배열을 다룰 땐 std430(SSBO)이 압도적으로 효율적이다.

### WebGPU에서 UBO 정의

```wgsl
struct Globals {
  view_proj: mat4x4<f32>,    // 64B
  camera_pos: vec3<f32>,     // 12B + 4B padding
  time: f32,                  // 4B
  resolution: vec2<f32>,     // 8B + 8B padding (struct 16B 정렬)
};

@group(0) @binding(0) var<uniform> globals: Globals;
```

WGSL은 std140-like 규칙을 따른다. 명시적으로 패딩 필드를 넣는 것이 안전하다:

```wgsl
struct Globals {
  view_proj: mat4x4<f32>,
  camera_pos: vec3<f32>,
  _pad0: f32,
  resolution: vec2<f32>,
  _pad1: vec2<f32>,
};
```

### 동적 업데이트 패턴 — Triple Buffering

```js
// 큰 UBO 하나, 세 영역으로 나눔
const SLOT_SIZE = 256; // 256B-aligned
const buffer = device.createBuffer({
  size: SLOT_SIZE * 3,
  usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST,
});

let frame = 0;
function render() {
  const offset = (frame % 3) * SLOT_SIZE;
  device.queue.writeBuffer(buffer, offset, frameData);
  
  pass.setBindGroup(0, bindGroup, [offset]); // dynamic offset
  // ...
  frame++;
}
```

GPU가 frame N을 그리는 동안 CPU는 frame N+1을 다른 영역에 쓴다 → **fence stall 0**.

## 🔬 내부 동작 원리

### UBO의 상수 캐시 경로

GPU 코어들은 **상수 캐시(constant cache, 8~16KB)**를 공유한다. UBO 데이터는 한 번 로드되면 모든 wavefront/warp가 broadcast로 동시 접근한다. 메모리 트랜잭션 한 번에 32~64개 thread가 같은 값을 받는다 → 사실상 **레지스터 수준 속도**.

```
warp (32 threads): 모두 globals.time 읽음
SSBO: 32 × 메모리 트랜잭션 (또는 coalesce 시 1회)
UBO: 1회 broadcast → 32 threads 동시 수신
```

### SSBO의 일반 메모리 경로

SSBO는 L1/L2 캐시를 거치는 일반 메모리. invocation마다 다른 인덱스로 읽기/쓰기가 가능해서 GPU는 보수적으로 처리한다. **coalesced access(연속된 thread가 연속된 주소를 읽음)**이면 SSBO도 거의 UBO 수준이지만, **scattered access**면 8~16배 느려진다.

### writeBuffer의 내부 비용

```
CPU code:
  device.queue.writeBuffer(ubo, 0, data) // 256B
        ↓
드라이버:
  staging memory allocate (heap)
  memcpy(staging, data)   // CPU L1/L2 cache
  enqueue COPY command
        ↓
GPU copy engine:
  DMA: staging → VRAM     // PCIe
  fence signal
        ↓
Graphics queue:
  wait fence → draw
```

256B 한 번은 큰 비용 아니지만, **명령 enqueue 자체의 오버헤드**가 1~5μs. 한 프레임에 1000번 writeBuffer 호출 = 1~5ms 순수 CPU 오버헤드.

### PCIe 전송 비용 감각

- 1MB 전송: PCIe 4.0 (32GB/s)에서 약 30μs (이론치). 실제로는 60~100μs.
- 16ms 프레임의 0.6% — 작아 보이지만, copy queue 동기화가 끼면 graphics queue가 1~3ms stall.
- **rule of thumb**: 매 프레임 GPU로 보내는 총량을 **< 100KB**로 유지.

## 💻 실험으로 확인하기

### 실험 1: UBO vs SSBO 속도 비교

같은 데이터(예: 1KB)를 UBO와 SSBO로 각각 만들고, 셰이더에서 100회 반복 읽기:

```wgsl
@compute @workgroup_size(64)
fn main() {
  var sum = 0.0;
  for (var i = 0u; i < 1000u; i++) {
    sum += globals.values[i]; // UBO version vs SSBO version
  }
}
```

WebGPU timestamp query로 측정 시 UBO가 2~5배 빠르다.

### 실험 2: std140 패딩 시각화

```js
const ubo = new ArrayBuffer(64);
const f32 = new Float32Array(ubo);
f32[0] = 1; f32[1] = 2; f32[2] = 3; // vec3 a
f32[3] = 999; // 패딩? or float b?
```

셰이더에서 `b`를 출력해 999가 나오면 패딩 없이 붙은 것, 0이 나오면 패딩이 차지한 것.

### 실험 3: writeBuffer 빈도 측정

Chrome `chrome://tracing`으로 한 프레임의 `queueSubmit`과 copy 시간을 본다. 매 프레임 1MB UBO 업데이트와 16B만 업데이트의 GPU 타임라인을 비교하면 copy queue 점유 시간이 명확히 다르다.

## ⚡ 성능 임팩트

| 패턴 | 비용 | 비고 |
|---|---|---|
| UBO 256B 매 프레임 1회 | < 1μs | 무시 가능 |
| UBO 1MB 매 프레임 1회 | ~60μs + sync | 100MB/s 대역폭 |
| writeBuffer 1000회 × 16B | 1~5ms CPU overhead | enqueue 비용 지배 |
| SSBO scattered read 1M | 5~10ms | coalesce 시 1ms |
| 잘못된 std140 패딩 | 메모리 1.5~2× | 캐시 미스 증가 |
| 인스턴스 1만개 mat4 (640KB) | UBO 불가 → SSBO | std430 정렬 활용 |

UI 프레임워크에서 흔한 안티패턴: **변경된 노드 하나마다 writeBuffer 호출**. 1000개 노드면 1000번 enqueue. 올바른 패턴은 **변경분을 모아 한 번에 큰 버퍼로 업로드**.

## 🤔 트레이드오프

**UBO vs SSBO**
- UBO: 작고 빠름, 모든 thread가 같은 값 읽을 때 최고.
- SSBO: 크기 자유, 동적 인덱싱·쓰기 가능. 캐시 경로 일반 메모리.
- 기준: **모든 invocation이 같은 값 + 64KB 이하 → UBO**, 그 외 SSBO.

**std140 vs std430**
- std140: 안전, GLSL/UBO 표준. 배열에서 메모리 낭비 큼.
- std430: 빽빽함, SSBO 전용. 일부 모바일 호환성 주의.

**Dynamic offset vs Multiple buffers**
- Dynamic offset: 버퍼 1개, 영역만 다름. bind 비용 적음.
- 여러 버퍼: 관리 단순, 버퍼 수 많으면 descriptor 한계.

**Push constants vs UBO**
(Vulkan/Direct3D 한정, WebGPU에는 push constant 없음)
- Push constants: 128~256B, 명령 버퍼에 직접 인라인. UBO보다 빠름.
- WebGPU에서는 dynamic offset + 작은 UBO로 비슷한 효과.

## 📌 핵심 정리

- **UBO는 broadcast 최적화된 상수 캐시 경로**, 64KB 이하 모두가 공유하는 값에 최적이다.
- **SSBO는 일반 메모리 경로**, 크기 자유·읽기 쓰기 가능하지만 UBO보다 느릴 수 있다.
- **std140의 vec3는 16B로 정렬**된다 → 패딩 필드 명시가 안전하다.
- **std430은 배열을 빽빽하게** 패킹 → SSBO 배열에 4배 메모리 절감.
- 매 프레임 writeBuffer는 **PCIe 전송 + 명령 enqueue** 두 비용. 빈도와 크기를 모두 관리.
- **Triple buffering + dynamic offset**으로 fence stall 없는 동적 업데이트.
- UI에서 변경된 모든 노드를 묶어 **한 번에 큰 버퍼로** 보내는 것이 표준.

## 🤔 생각해볼 문제

1. UI 트리에 노드가 1만 개 있고 매 프레임 그중 100개의 transform이 바뀐다. UBO 하나에 모든 transform을 두고 부분 업데이트 vs SSBO에 두고 부분 업데이트 — 어느 쪽이 빠를까? 변경 노드가 점점 늘어나면 전환점은 어디인가?
2. `struct { vec3 pos; vec3 normal; float roughness; }`를 std140으로 정의했을 때 실제 크기는? 어떻게 재배치하면 가장 효율적인가?
3. WebGPU는 push constants가 없다. Vulkan에서 push constant로 처리하던 "draw call마다 다른 작은 데이터(예: object ID)"를 WebGPU에서는 어떤 패턴으로 구현할까?

---

<div align="center">

[← 이전: 정점/인덱스 버퍼](./01-vertex-index-buffer.md) | [🏠 홈](../README.md) | [다음: 텍스처 메모리 →](./03-texture-memory-compression.md)

</div>
