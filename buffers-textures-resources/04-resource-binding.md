# Chapter 4.4. 리소스 바인딩 — Bind Group / Descriptor

> **🎯 핵심 질문**: 셰이더가 텍스처와 버퍼를 쓰려면 어떻게든 GPU에 "이 자리에 이 리소스가 있다"고 알려줘야 한다. WebGPU는 왜 이걸 `BindGroup`이라는 묶음 단위로 만들었을까? 매 드로우콜마다 텍스처를 바꾸는 것이 왜 그렇게 비싼가? 그리고 UI 한 프레임에서 수천 개 요소를 그릴 때 바인딩 전환을 최소화하는 전략은?

## 🔍 왜 이게 존재하는가

GPU 셰이더 코드는 `texture0`, `uniforms`, `lightBuffer` 같은 이름으로 리소스를 참조한다. 하지만 실제로 셰이더가 호출될 때 GPU는 이 이름들이 **VRAM의 어느 주소에** 매핑되어 있는지 알아야 한다. 이 매핑 정보를 **descriptor**(Vulkan/D3D12) 또는 **bind group**(WebGPU)이라 한다.

매 드로우콜마다 "이 셰이더에 이 텍스처 5개, 버퍼 3개를 연결"이라고 따로 지정하면 GPU의 명령 큐가 매번 descriptor를 다시 빌드해야 한다. **명령당 1~10μs의 CPU 오버헤드**, GPU 입장에서도 fetch 단위 캐시 무효화 비용이 든다. 10,000회 draw call이면 10~100ms — 한 프레임을 통째로 잡아먹는다.

해결책은 **리소스들을 미리 묶어두고, 묶음 단위로 한 번에 바인딩하는 것**. WebGPU의 `BindGroup`, Vulkan의 `DescriptorSet`, D3D12의 `Root Signature`가 모두 같은 아이디어다.

UI 프레임워크 관점에서 React Native, Flutter, 브라우저 합성기는 모두 이 "바인딩 비용"을 줄이려고 batching 전략을 쓴다. 같은 텍스처를 쓰는 사각형들을 모아 한 번에 그리는 것이 핵심 최적화다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "drawCall마다 texture binding을 다시 해도 GPU가 빠르니까 괜찮을 것."**
빠른 건 셰이더 실행이지, **상태 전환(state change)**이 아니다. 텍스처를 바꾸는 순간 GPU의 텍스처 유닛은 캐시를 비우고, 새 텍스처의 swizzle/format을 다시 로드한다. 비교적 무거운 동기화 작업이다.

**오해 2: "BindGroup은 그냥 텍스처/버퍼를 묶은 거잖아? 매 프레임 새로 만들면 되지."**
`createBindGroup()`은 드라이버 입장에서 **descriptor pool 할당 + GPU-visible 메모리 쓰기**. 60fps에서 매 프레임 수천 개를 만들면 CPU 오버헤드가 2~5ms. **BindGroup은 가능한 한 캐시·재사용**해야 한다.

**오해 3: "BindGroup 안에 모든 리소스를 다 넣어두면 편하지."**
WebGPU는 일반적으로 **4개 슬롯의 BindGroup**(set 0, 1, 2, 3)을 가진다. 변경 빈도가 다른 리소스를 같은 group에 넣으면, 자주 바뀌는 것 하나 때문에 안 바뀌는 것도 같이 재바인딩되어 비용이 폭발한다.

**오해 4: "WebGPU에서 BindGroup은 그냥 Vulkan descriptor의 이름만 바꾼 것."**
WebGPU는 의도적으로 더 엄격한 모델 — BindGroup의 **layout**이 PipelineLayout과 정확히 일치해야 하고, dynamic offset 지원이 제한적. 더 안전하지만 더 빈번한 BindGroup 생성을 유도하기 쉽다.

## ✨ 올바른 이해와 사용

### WebGPU의 4-slot BindGroup 모델

```
@group(0) ─ 글로벌 (카메라, time, 조명)        ─ 프레임당 1번 변경
@group(1) ─ 머티리얼 (텍스처, 머티리얼 UBO)    ─ 머티리얼 변경 시
@group(2) ─ 오브젝트 (모델 변환 행렬)           ─ 드로우콜마다
@group(3) ─ 인스턴스 데이터 (스토리지 버퍼)     ─ 거의 안 변경
```

이 **빈도 계층(frequency hierarchy)**가 핵심. WebGPU는 set N을 바인딩하면 N+1 이상만 무효화한다(드라이버 따라).

```
변경:        group 0  group 1  group 2  group 3
프레임 시작   변경      유지     유지     유지     ← set 0만 재바인딩
머티리얼 A    유지     변경     유지     유지     ← set 1만
머티리얼 A 오브 1, 2, 3 → set 2만 매번 변경
```

### 셰이더 측 선언

```wgsl
@group(0) @binding(0) var<uniform> globals: Globals;
@group(0) @binding(1) var samp: sampler;

@group(1) @binding(0) var albedo: texture_2d<f32>;
@group(1) @binding(1) var<uniform> material: Material;

@group(2) @binding(0) var<uniform> model: ModelTransform;
```

### CPU 측 BindGroup 생성

```js
const groupGlobal = device.createBindGroup({
  layout: pipeline.getBindGroupLayout(0),
  entries: [
    { binding: 0, resource: { buffer: globalsUBO } },
    { binding: 1, resource: sampler },
  ],
});

// 머티리얼별로 미리 만들어두기
const materialGroups = materials.map(mat => device.createBindGroup({
  layout: pipeline.getBindGroupLayout(1),
  entries: [
    { binding: 0, resource: mat.albedoView },
    { binding: 1, resource: { buffer: mat.uniformBuffer } },
  ],
}));

// 렌더 루프
pass.setBindGroup(0, groupGlobal); // 프레임당 한 번
for (const obj of scene) {
  pass.setBindGroup(1, materialGroups[obj.materialId]); // 머티리얼 바뀔 때만
  pass.setBindGroup(2, objectGroups[obj.id], [obj.dynOffset]); // 매 오브젝트
  pass.drawIndexed(obj.indexCount);
}
```

### 정렬해서 바인딩 횟수 최소화

머티리얼 ID로 오브젝트를 정렬한 뒤 순회 → set 1 변경이 머티리얼 종류 수만큼만 발생.

```
정렬 전: A B C A B C A B C → set 1 변경 9회
정렬 후: A A A B B B C C C → set 1 변경 3회
```

### Dynamic Offset로 BindGroup 재사용

같은 BindGroup에 큰 UBO를 두고, 영역만 offset으로 가리키면 BindGroup 자체는 1개로 끝.

```js
// UBO 한 개에 N개 오브젝트 데이터
const objectUBO = device.createBuffer({
  size: 256 * 1000, // 256B-aligned slot × 1000개
  usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST,
});

const bg = device.createBindGroup({
  layout: layout,
  entries: [{
    binding: 0,
    resource: { buffer: objectUBO, offset: 0, size: 256 },
  }],
});

// 사용 시
for (let i = 0; i < 1000; i++) {
  pass.setBindGroup(2, bg, [i * 256]); // dynamic offset
  pass.drawIndexed(...);
}
```

## 🔬 내부 동작 원리

### Descriptor의 GPU 측 표현

descriptor는 GPU의 작은 GPU-visible 메모리 블록에 **리소스 메타데이터**(주소, 크기, 포맷, swizzle)를 모은 구조다. setBindGroup은 사실상 이 메타데이터 블록의 **포인터를 셰이더 코어의 레지스터에 기록**하는 일.

```
GPU 메모리 (descriptor heap):
0x1000: [texture A: ptr, format, swizzle]
0x1100: [buffer B: ptr, size, stride]
0x1200: [sampler C: filter, wrap, ...]

BindGroup = [0x1000, 0x1100, 0x1200] 묶음
```

setBindGroup → "다음 draw부터는 이 descriptor 묶음 사용해라" 명령을 명령 버퍼에 기록.

### State Change 비용의 진짜 정체

1. **CPU 측**: 드라이버가 descriptor heap에 새 entry 작성, validation, command buffer encode.
2. **GPU 측**:
   - 텍스처 유닛 캐시 부분 무효화 (이전 텍스처 데이터 버림)
   - 새 descriptor의 swizzle/포맷에 맞춰 fetch 유닛 재구성
   - 셰이더 코어의 binding slot 레지스터 업데이트
3. **Pipeline 변경**이 끼면 비용이 훨씬 더 큼 (셰이더 코드 자체가 바뀌므로 instruction cache flush).

대략적인 비용 순위:
```
가벼움 ──→ 무거움
dynamic offset 변경 < setBindGroup < setPipeline < setRenderPass
```

### Descriptor Indexing (Bindless)

최신 GPU는 **bindless** 모델 지원 — 셰이더가 텍스처 ID를 런타임에 받아 거대한 descriptor 배열에서 인덱싱. 머티리얼마다 BindGroup을 새로 바인딩할 필요 없음.

```wgsl
// 가상 코드 (WebGPU는 bindless 부분 지원 중)
@group(0) @binding(0) var textures: binding_array<texture_2d<f32>>;
fn main() {
  let color = textureSample(textures[mat_id], samp, uv);
}
```

WebGPU에서는 아직 제한적이지만 `descriptor_indexing` extension으로 점차 지원.

### Vulkan vs WebGPU 모델 차이

| 측면 | Vulkan | WebGPU |
|---|---|---|
| 슬롯 수 | 4~32 (디바이스 limit) | 4 (표준) |
| Descriptor pool | 직접 관리 | 드라이버 숨김 |
| Dynamic offset | 풍부 | UBO/SSBO 일부 |
| Bindless | 확장으로 풍부 | 제한적 |
| Push descriptor | 지원 | 미지원 |

WebGPU는 **보안과 호환성**을 위해 의도적으로 단순화 → 약간의 성능 손해, 큰 안정성.

## 💻 실험으로 확인하기

### 실험 1: BindGroup 변경 빈도 측정

같은 1000개 오브젝트를 (a) 머티리얼 정렬 안 함 vs (b) 정렬 후 그리기. Chrome `chrome://tracing`으로 `setBindGroup` 호출 수와 CPU 시간 비교. 정렬 시 호출 수가 1/N로 감소.

### 실험 2: BindGroup 재사용 vs 매 프레임 생성

```js
// A: 매 프레임 새로 만듦
function frameA() {
  for (let i = 0; i < 1000; i++) {
    const bg = device.createBindGroup(...); // 비싸다
    pass.setBindGroup(0, bg);
  }
}
// B: 한 번만 만들고 재사용
const groups = Array.from({length: 1000}, () => device.createBindGroup(...));
function frameB() {
  for (let i = 0; i < 1000; i++) pass.setBindGroup(0, groups[i]);
}
```

CPU 시간 측정 시 B가 5~10배 빠름.

### 실험 3: Dynamic Offset

위 B 패턴을 dynamic offset 1개 BindGroup으로 바꿔보기. 메모리·생성 비용 더욱 감소.

### 실험 4: Pipeline state change

다른 셰이더(파이프라인)를 매 draw마다 바꾸는 경우 vs 같은 파이프라인 내에서 BindGroup만 바꾸는 경우. 5~20배 차이.

## ⚡ 성능 임팩트

| 상황 | 비용 | 비고 |
|---|---|---|
| setBindGroup (재사용 BG) | 0.3~1μs (CPU) | 가장 흔한 경우 |
| createBindGroup | 5~20μs | 재사용 강력 권장 |
| setBindGroup with dyn offset | 0.5μs | UBO 영역만 바뀜 |
| setPipeline | 2~10μs | 더 큰 상태 전환 |
| 1만 드로우, 정렬 안 함 | BindGroup 변경 1만 회 | 5~10ms |
| 1만 드로우, 머티리얼 정렬 | BindGroup 변경 10~100회 | 0.1ms |
| 텍스처 캐시 flush per BindGroup | GPU 측 ~50ns | 누적 시 큼 |
| Bindless (가능 시) | BindGroup 변경 거의 0 | 미래 표준 |

UI 프레임워크는 **같은 텍스처(아틀라스)를 쓰는 모든 사각형을 한 번에 그리도록** batch를 짠다. BindGroup은 거의 변하지 않고, dynamic offset으로 오브젝트 transform만 바꾸는 형태가 이상적.

## 🤔 트레이드오프

**BindGroup 미리 만들기 vs 동적 생성**
- 미리: CPU 시간 절감, 메모리 사용 증가.
- 동적: 메모리 절약, 매번 생성 비용. 변경이 거의 없는 리소스에는 미리가 무조건 우위.

**Group 수 늘리기 vs 한 group에 몰기**
- 분리: 변경 빈도별로 무효화 범위 축소.
- 통합: setBindGroup 호출 1번. 다 변경되어야 하는 상황에서 유리.

**Dynamic offset vs Multiple BindGroups**
- Dynamic offset: BindGroup 수 1개. layout 동일 가정.
- Multiple BGs: 다른 텍스처/포맷에 적합. 메모리·관리 비용 큼.

**Bindless vs Bound**
- Bindless: 상태 전환 비용 거의 0, 셰이더 복잡.
- Bound: 단순, 호환성 좋음, batching 의존.

**정렬 비용 vs 바인딩 비용**
- 매 프레임 sort: O(N log N) CPU.
- 정렬 없이 바인딩: O(N) state change.
- N이 크고 머티리얼이 적으면 sort가 압도적 이득.

## 📌 핵심 정리

- **BindGroup/DescriptorSet은 셰이더 리소스 매핑을 묶어 한 번에 바인딩**하는 단위.
- WebGPU는 **4-slot 빈도 계층** 모델 — 글로벌/머티리얼/오브젝트/인스턴스로 나누는 것이 표준.
- `createBindGroup`은 비싸므로 **재사용**, `setBindGroup`은 싸므로 자주 호출 OK.
- **머티리얼 정렬**로 setBindGroup 횟수를 머티리얼 종류 수로 줄임.
- **Dynamic offset**으로 한 BindGroup의 영역만 바꾸는 패턴이 가장 가볍다.
- 상태 전환 비용 순위: `dynamic offset < setBindGroup < setPipeline < setRenderPass`.
- UI는 같은 아틀라스를 쓰는 요소들을 한 batch로 묶어 BindGroup을 거의 안 바꾸는 것이 핵심 최적화.

## 🤔 생각해볼 문제

1. UI에서 동적으로 텍스트가 추가/제거된다. 아틀라스가 가득 차서 새 아틀라스를 만들면 BindGroup도 새로 만들어야 한다. 이 비용을 어떻게 분산시킬 수 있을까? (힌트: 두 아틀라스 사용, layered atlas)
2. WebGPU에서 한 프레임에 1만 개 다른 머티리얼을 쓰는 게임을 만든다면, 1만 개 BindGroup을 미리 만들어 두는 게 메모리상 문제일까? 한 BindGroup이 차지하는 GPU-visible 메모리는 얼마나 될까?
3. Vulkan의 push constants는 BindGroup도 dynamic offset도 거치지 않고 바로 셰이더에 작은 데이터를 전달한다. WebGPU에 없는 이유와, 미래에 추가된다면 어떤 use case가 가장 큰 이득을 볼지 추측해보자.

---

<div align="center">

[← 이전: 텍스처 메모리](./03-texture-memory-compression.md) | [🏠 홈](../README.md) | [다음: 프레임버퍼와 오프스크린 →](./05-framebuffer-offscreen.md)

</div>
