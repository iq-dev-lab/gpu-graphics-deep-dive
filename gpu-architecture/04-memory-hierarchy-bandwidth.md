# Chapter 1.4. 메모리 계층과 대역폭 지배

> **🎯 핵심 질문**: 왜 최신 GPU의 ALU는 절반 이상이 노는데 프레임타임은 여전히 메모리에 묶여 있는가? "memory-bound"라는 단어의 진짜 의미는 무엇인가?

## 🔍 왜 이게 존재하는가

현대 GPU의 산술 처리량은 압도적으로 크다. RTX 4090은 약 83 TFLOPS, M2 Pro 통합 GPU는 약 6.8 TFLOPS다. 반면 메모리 대역폭은 1008 GB/s(4090)와 200 GB/s(M2 Pro) 수준이다. 비율을 보자.

- RTX 4090: 83000 GFLOP/s ÷ 1008 GB/s ≈ **82 FLOP per byte** (이상치)
- M2 Pro: 6800 GFLOP/s ÷ 200 GB/s ≈ **34 FLOP per byte**

이게 무슨 뜻인가? FP32 4바이트를 메모리에서 한 번 읽어오는 시간 동안 ALU가 82회 연산을 할 수 있다는 뜻이다. **즉 셰이더가 픽셀당 82회 미만의 ALU 연산만 한다면, ALU는 놀고 메모리만 빵빵 돈다.** 이런 워크로드를 "memory-bound"라 부른다.

대부분의 그래픽스 워크로드는 본질적으로 memory-bound다. 텍스처 샘플링은 픽셀당 메모리 읽기를 강제하고, 정점 데이터는 큰 버퍼에서 스트리밍되며, 프레임버퍼 쓰기도 대역폭을 잡아먹는다. 그래서 GPU 설계자들은 ALU만 늘리는 대신 **계층적 메모리 시스템**을 쌓는다.

```text
        용량 작음 ↑ ↓ 대역폭 큼
┌──────────────────────────────────────┐
│ 레지스터    수십 KB/SM    ~수십 TB/s │  ← 사이클당 접근
│ 공유메모리  ~100 KB/SM    ~10 TB/s   │  ← workgroup 내 공유
│ L1 캐시     ~128 KB/SM    ~5 TB/s    │
│ L2 캐시     6~96 MB       ~3 TB/s    │  ← 칩 전체 공유
│ VRAM        8~24 GB       ~1 TB/s    │  ← GDDR6X/HBM
│ 시스템 RAM  16~128 GB     ~50 GB/s   │  ← PCIe 너머
└──────────────────────────────────────┘
        용량 큼 ↓ ↑ 대역폭 작음
```

레지스터에서 시스템 RAM까지 4~5 자릿수 대역폭 차이가 난다. 셰이더 코드 한 줄이 어느 계층을 건드리느냐가 성능을 결정한다.

## 😱 흔한 오해 또는 잘못된 사용

오해: "GPU는 빠르니까 메모리 접근도 빠를 것이다", "텍스처 한 번 더 읽는 것쯤이야".

다음은 대역폭을 낭비하는 흔한 패턴이다.

```wgsl
// 안 좋음 — 인접 스레드가 흩어진 메모리를 읽는다 (uncoalesced)
@compute @workgroup_size(64)
fn bad(@builtin(global_invocation_id) gid : vec3<u32>) {
    let i = gid.x;
    // 스레드 i가 메모리 [i * 1024] 위치를 읽음
    // → 워프 32스레드가 32 × 1024 = 32K 떨어진 32개 위치
    // → 32번의 별도 메모리 트랜잭션
    let val = bigBuf[i * 1024u];
    output[i] = val * 2.0;
}
```

워프 32스레드가 메모리를 읽는데, 인접 스레드의 주소가 1024바이트씩 떨어져 있으면 GPU는 **32번의 별도 메모리 트랜잭션**을 발행한다. 한 번에 128바이트(또는 더 큰 캐시 라인) 단위로 가져오는데 그중 4바이트만 쓰니, 대역폭 효율 약 3%.

또 다른 잘못된 패턴: 텍스처를 픽셀 셰이더에서 반복적으로 샘플링.

```wgsl
// 안 좋음 — 같은 픽셀에서 같은 텍스처를 여러 번 샘플링
@fragment
fn fs(@location(0) uv : vec2<f32>) -> @location(0) vec4<f32> {
    let a = textureSample(tex, samp, uv).rgb;
    let b = textureSample(tex, samp, uv).rgb;   // 캐시는 도와주지만 트랜잭션은 발행됨
    let c = textureSample(tex, samp, uv + vec2(0.001, 0.0)).rgb;
    // 같은 데이터를 계속 읽음 — 변수에 저장하지 않아 컴파일러가 캐시 못 함
    return vec4<f32>((a + b + c) / 3.0, 1.0);
}
```

그리고 가장 비싼 함정: **CPU↔GPU 왕복(read-back)**. CPU에서 GPU로 데이터를 보내고, GPU에서 계산한 결과를 다시 CPU로 가져와 분기에 쓰는 패턴.

```js
// 안 좋음 — 매 프레임 GPU 결과를 CPU로 회수해서 판단
const result = await readBackFromGPU();  // 16ms 스톨!
if (result.brightness > 0.5) {
    dispatchTonemapA();
} else {
    dispatchTonemapB();
}
```

PCIe 왕복은 수십 µs ~ 수 ms 지연. 한 프레임 안에서 두 번 이상 일어나면 60fps는 끝.

## ✨ 올바른 이해와 사용

올바른 멘탈 모델은 다음과 같다.

> **GPU 성능 = min(ALU 처리량, 메모리 대역폭) × 효율.**

셰이더의 산술 강도(arithmetic intensity)를 계산하라. "메모리 1바이트 읽을 때마다 ALU 몇 연산을 하는가". 이 값이 GPU의 "roofline"보다 낮으면 memory-bound, 높으면 compute-bound. 대부분의 일반 셰이더는 1~10 FLOP/byte 영역에 있어 memory-bound다.

**기본 원칙 3가지.**

1. **Coalesced access.** 인접 스레드가 인접 메모리를 읽도록 인덱스를 설계한다. 워프 32스레드 → 연속 128바이트(또는 256바이트) 한 번에.

2. **공유 메모리(shared memory) 활용.** 같은 데이터를 워크그룹 안 여러 스레드가 쓰면, 한 번 VRAM에서 공유 메모리로 가져와 재사용한다.

3. **읽기 줄이기.** 한 번 읽은 값은 변수에 저장. LUT보다 즉시 계산이 싸기도 함. 텍스처 압축(BCn, ASTC) 활용.

WGSL로 coalesced access를 보자.

```wgsl
// 좋음 — 인접 스레드가 인접 메모리
@compute @workgroup_size(64)
fn good(@builtin(global_invocation_id) gid : vec3<u32>) {
    let i = gid.x;
    // 워프 32스레드 → 메모리 [0..31] 연속 128바이트 한 번에
    let val = bigBuf[i];
    output[i] = val * 2.0;
}
```

공유 메모리를 쓰는 컴퓨트 셰이더 예 (이미지 블러).

```wgsl
var<workgroup> tile : array<vec4<f32>, 256>;   // 16×16 워크그룹용 공유 메모리

@compute @workgroup_size(16, 16)
fn blur(@builtin(local_invocation_id) lid : vec3<u32>,
        @builtin(global_invocation_id) gid : vec3<u32>) {
    let localIdx = lid.y * 16u + lid.x;
    // 1. VRAM → 공유 메모리 로드 (워크그룹 전체가 협력)
    tile[localIdx] = textureLoad(srcTex, vec2<i32>(gid.xy), 0);
    workgroupBarrier();

    // 2. 공유 메모리에서 이웃 9픽셀 평균 (VRAM 재방문 없음)
    var sum = vec4<f32>(0.0);
    for (var dy = -1; dy <= 1; dy = dy + 1) {
        for (var dx = -1; dx <= 1; dx = dx + 1) {
            let nx = i32(lid.x) + dx;
            let ny = i32(lid.y) + dy;
            if (nx >= 0 && nx < 16 && ny >= 0 && ny < 16) {
                sum = sum + tile[ny * 16 + nx];
            }
        }
    }
    textureStore(dstTex, vec2<i32>(gid.xy), sum / 9.0);
}
```

VRAM에서 픽셀당 1번 읽고, 공유 메모리에서 9번 재사용. 대역폭 효율 9배 향상.

## 🔬 내부 동작 원리

GPU 메모리 계층의 각 단계와 그 동작을 자세히 보자.

**1. 레지스터.** SM 안의 거대한 레지스터 파일(파일당 수만 개). 워프가 컨텍스트 스위칭할 때 레지스터를 옮기지 않는다(워프별로 영구 할당). 그래서 zero-cost 스위치가 가능. 단, 한 셰이더가 너무 많은 레지스터를 쓰면 SM에 상주할 수 있는 워프 수가 줄어 점유율(occupancy) 하락 → 메모리 지연을 못 가린다.

**2. 공유 메모리(shared memory) / L1.** 워크그룹 단위로 접근. 보통 L1 캐시와 같은 SRAM을 공유. 명시적으로 할당해야 함(`var<workgroup>`). 32개 뱅크로 나뉘어 있어 같은 뱅크 동시 접근 시 충돌(bank conflict)로 직렬화됨.

**3. L2 캐시.** 칩 전체 공유. SM이 VRAM에 가기 전 마지막 캐시. 텍스처/버퍼 모두 통과. 보통 4~96 MB.

**4. VRAM.** GDDR6X(4090) 또는 HBM(데이터센터급). 통합 메모리(UMA, Apple/콘솔)에선 CPU와 공유.

**Coalesced access의 정확한 동작.** GPU 메모리 컨트롤러는 워프 단위로 메모리 요청을 모은다. 한 워프 32스레드가 연속된 128바이트(4B × 32)를 읽으면 **단일 트랜잭션**으로 완료. 흩어져 있으면 캐시 라인 단위로 여러 트랜잭션이 발행된다.

```text
시나리오 A: Coalesced (이상적)
스레드:  T0  T1  T2  ...  T31
주소:   [0] [4] [8] ... [124]
           └────── 128 byte 한 번 ─────┘
트랜잭션: 1개,  대역폭 효율: 100%

시나리오 B: Strided (나쁨)
스레드:  T0    T1    T2    ...  T31
주소:   [0] [128] [256] ... [3968]
트랜잭션: 32개, 캐시 라인당 4바이트만 사용
대역폭 효율: 4/128 = 3%

시나리오 C: Random (최악)
주소: 모두 다른 페이지, 다른 뱅크
트랜잭션: 32개 + TLB 미스 + 페이지 워크
대역폭 효율: <1%
```

**파이프라인 단계와 메모리 부담.**

```text
Vertex   :  Vertex Buffer (VRAM read, 보통 coalesced)
Raster   :  Z-buffer (read/write), Stencil
Fragment :  Texture (random access, 캐시에 크게 의존)
           + Z-test → Z-buffer write
ROP      :  Color attachment write (compress/decompress)
```

프래그먼트 셰이더의 텍스처 샘플링이 가장 큰 메모리 부담이다. 텍스처는 2D로 공간 지역성을 살리는 **z-curve(swizzled) 레이아웃**으로 저장되며, 인접 픽셀 샘플링이 같은 캐시 라인을 맞도록 설계됐다. 그래서 화면 위에서 인접한 픽셀들은 자연스럽게 캐시 효율이 좋다 — 이게 GPU의 텍스처 캐시가 작아도 동작하는 비밀이다.

**모바일 타일 기반 렌더링(TBR/TBDR).** Apple, Qualcomm, ARM Mali는 화면을 32×32 같은 타일로 나눠 렌더한다. 한 타일이 끝나야 다음 타일로. 이때 frame buffer를 칩 안 SRAM에 두고 외부 VRAM 트래픽을 90%+ 줄인다. 모바일이 데스크톱 대비 대역폭이 한참 작은데도 살아남는 비결.

## 💻 실험으로 확인하기

Coalesced vs strided 접근의 대역폭 차이를 직접 측정한다.

```html
<button id="run">Measure</button>
<pre id="out"></pre>
<script type="module">
const adapter = await navigator.gpu.requestAdapter();
const device  = await adapter.requestDevice();

const N = 1 << 22;   // 4M floats = 16MB
const STRIDE = 1024;

const code = `
struct U { stride : u32 };
@group(0) @binding(0) var<storage, read> src : array<f32>;
@group(0) @binding(1) var<storage, read_write> dst : array<f32>;
@group(0) @binding(2) var<uniform> u : U;

@compute @workgroup_size(64)
fn coalesced(@builtin(global_invocation_id) gid : vec3<u32>) {
    let i = gid.x;
    if (i >= arrayLength(&dst)) { return; }
    dst[i] = src[i] * 2.0;
}

@compute @workgroup_size(64)
fn strided(@builtin(global_invocation_id) gid : vec3<u32>) {
    let i = gid.x;
    if (i >= arrayLength(&dst)) { return; }
    let stride = u.stride;
    let idx = (i * stride) % arrayLength(&src);
    dst[i] = src[idx] * 2.0;
}`;

const module = device.createShaderModule({ code });
const src = device.createBuffer({ size: N*4, usage: GPUBufferUsage.STORAGE });
const dst = device.createBuffer({ size: N*4, usage: GPUBufferUsage.STORAGE });
const ubo = device.createBuffer({ size: 16, usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST });
device.queue.writeBuffer(ubo, 0, new Uint32Array([STRIDE]));

async function measure(entry) {
    const pipeline = device.createComputePipeline({
        layout: 'auto',
        compute: { module, entryPoint: entry }
    });
    const bg = device.createBindGroup({
        layout: pipeline.getBindGroupLayout(0),
        entries: [
            { binding: 0, resource: { buffer: src } },
            { binding: 1, resource: { buffer: dst } },
            { binding: 2, resource: { buffer: ubo } },
        ]
    });
    const ITER = 50;
    const t0 = performance.now();
    for (let k = 0; k < ITER; k++) {
        const enc = device.createCommandEncoder();
        const pass = enc.beginComputePass();
        pass.setPipeline(pipeline);
        pass.setBindGroup(0, bg);
        pass.dispatchWorkgroups(Math.ceil(N / 64));
        pass.end();
        device.queue.submit([enc.finish()]);
    }
    await device.queue.onSubmittedWorkDone();
    const ms = (performance.now() - t0) / ITER;
    const bytes = N * 4 * 2;  // read + write
    const gbs = bytes / (ms / 1000) / 1e9;
    return { ms, gbs };
}

document.getElementById('run').onclick = async () => {
    const a = await measure('coalesced');
    const b = await measure('strided');
    document.getElementById('out').textContent =
`Coalesced: ${a.ms.toFixed(2)} ms, ${a.gbs.toFixed(1)} GB/s
Strided  : ${b.ms.toFixed(2)} ms, ${b.gbs.toFixed(1)} GB/s
Ratio    : ${(b.ms / a.ms).toFixed(1)}x slower`;
};
</script>
```

전형적 결과(M2 Pro): Coalesced 약 180 GB/s (이론치 200의 90%), Strided 약 8 GB/s. **22배 차이.** Chrome DevTools Performance, Spector.js, RenderDoc의 메모리 통계로도 확인 가능.

## ⚡ 성능 임팩트

| 셰이더 패턴 | 대역폭 활용 | 1080p 60fps 가능? |
|---|---|---|
| Coalesced read, 단순 ALU | ~90% peak | 네 |
| Random texture sample (없는 mip) | ~5-10% | 모바일에선 불가 |
| 공유 메모리 활용 블러 | ~70% peak | 네 |
| 같은 픽셀 8회 texture re-fetch | ~30% | 마진 적음 |
| CPU read-back per frame | N/A (스톨) | 절대 불가 |

**실제 사례.** SSAO(screen-space ambient occlusion)를 픽셀당 16 샘플로 구현 시, 텍스처 페치가 픽셀당 16회 일어난다. 무작위 노이즈 패턴으로 샘플 위치를 잡으면 캐시 미스 폭증 → 4.2ms. 같은 알고리즘을 공유 메모리로 타일 단위 캐싱 시 1.6ms. 약 2.6배.

**텍스처 압축의 효과.** 1024×1024 RGBA8 텍스처는 4MB. BC7 압축 시 1MB. 대역폭 4배 절약. 화질 차이는 거의 없다. 모바일 게임이 ASTC를 쓰는 이유다.

## 🤔 트레이드오프

1. **공유 메모리 vs 재계산.** 공유 메모리 사용은 워크그룹 크기/모양을 제약한다. 작은 값은 그냥 재계산이 낫기도 함.

2. **압축 vs 디코드 비용.** BCn은 GPU 하드웨어 디코더가 있어 거의 무료지만, JPEG/PNG는 CPU 디코드가 필요. 메모리 절감만 보고 압축을 과하게 쓰면 CPU가 병목이 된다.

3. **점유율(occupancy) vs 레지스터.** 셰이더가 레지스터를 많이 쓰면 SM에 동시 상주 워프 수가 줄어 메모리 지연을 못 숨긴다. 그렇다고 너무 줄이면 변수마다 spill로 더 느려짐.

4. **타일 렌더링 vs 즉시 모드.** 모바일 TBR은 대역폭에 좋지만 화면 전체에 의존하는 효과(예: 진정한 스크린스페이스 반사)에는 추가 패스가 필요. 데스크톱 IMR은 자유롭지만 대역폭을 그대로 소모.

5. **PCIe 비용 vs UMA.** 통합 메모리는 전송이 무료지만 CPU와 메모리 컨트롤러를 공유해 간섭. 대용량 데이터셋에선 분리된 VRAM이 유리.

## 📌 핵심 정리

- 메모리 대역폭이 ALU 처리량보다 먼저 한계가 된다 (대부분의 셰이더).
- 계층: 레지스터 → 공유메모리 → L1/L2 → VRAM → 시스템 RAM (자릿수 차이).
- **Coalesced access**: 인접 스레드 = 인접 메모리, 워프당 1 트랜잭션.
- 공유 메모리로 VRAM 트래픽을 N배 줄일 수 있다 (워크그룹 내 재사용).
- 텍스처는 z-curve 레이아웃 + 압축(BCn/ASTC) + 밉맵 활용.
- CPU read-back은 프레임 스톨 — 절대 피하라.
- 모바일은 TBR로 외부 대역폭을 90% 줄임.

## 🤔 생각해볼 문제

**Q1.** 셰이더에서 같은 텍스처를 같은 좌표로 두 번 읽으면 비용은 한 번의 두 배인가?

해설: 거의 아니다. 첫 읽기에서 L1/L2/텍스처 캐시에 들어가므로 두 번째는 캐시 히트가 일반적. 다만 컴파일러는 명시적 변수에 저장하지 않은 경우 중복 읽기를 유지할 수 있으며, 셰이더 명령 수가 늘어난다. 변수에 저장하는 게 안전.

**Q2.** "이 셰이더가 ALU-bound인지 memory-bound인지" 어떻게 판단하나?

해설: 가장 간단한 실험은 (1) ALU 명령을 ×2로 늘려봐서 시간이 거의 안 변하면 memory-bound (대역폭이 한계), (2) 텍스처 해상도를 1/4로 줄여봐서 시간이 줄면 memory-bound. 도구로는 Nsight, RenderDoc, Xcode의 "ALU active %"와 "memory stall %" 메트릭을 본다. roofline 모델로 산술 강도(FLOP/byte)를 계산해 GPU의 ridge point와 비교하는 정량 분석도 가능.

**Q3.** Compose의 `Modifier.graphicsLayer()`나 Browser의 `will-change: transform`은 GPU 메모리 관점에서 무엇을 하는가?

해설: 이들은 해당 컴포넌트를 별도의 GPU 텍스처(레이어)로 분리해 캐싱한다. 즉 매 프레임 다시 그리지 않고 그 텍스처를 이동/회전/투명도 조정만 한다. 메모리 측면에선 텍스처 메모리를 추가로 잡아먹지만, 셰이더 호출과 대역폭은 절약. 남용하면 VRAM이 부족해져 시스템 RAM 스왑이 발생, 오히려 느려진다. Apple SwiftUI의 `drawingGroup()`, Flutter의 `RepaintBoundary`도 같은 원리.

---

<div align="center">

[← 이전: 분기 발산](./03-branch-divergence.md) | [🏠 홈](../README.md) | [다음: CPU↔GPU 경계 →](./05-cpu-gpu-boundary.md)

</div>
