# Chapter 1.2. SIMT 실행 모델 — 워프와 웨이브프런트

> **🎯 핵심 질문**: NVIDIA 워프(32)·AMD 웨이브프런트(64)처럼 수천 스레드가 같은 명령 포인터를 공유하는 SIMT 모델은 CPU SIMD와 무엇이 다르고, 그 차이가 셰이더 성능에 어떻게 새어 나오는가?

## 🔍 왜 이게 존재하는가

GPU가 처리량 기계라는 건 1장에서 봤다. 그럼 그 처리량을 어떻게 짤 것인가? 가장 단순한 답은 **명령어 한 개를 여러 데이터에 적용**하는 SIMD(Single Instruction, Multiple Data)다. CPU의 SSE/AVX/NEON이 이 방식이다. 그러나 SIMD는 프로그래머가 "이 8개 float을 묶어 한 명령으로 처리한다"는 걸 명시해야 하고, 분기·조건은 마스크로 직접 다뤄야 한다. 셰이더 코드 한 줄 한 줄을 SIMD로 짜라면 그래픽 프로그래밍은 지옥이 된다.

NVIDIA가 G80(2006, 첫 CUDA)에서 도입한 **SIMT(Single Instruction, Multiple Threads)** 는 이 문제를 해결한다. 프로그래머는 한 스레드 분량의 코드만 짠다. 하드웨어가 같은 명령 포인터를 공유하는 **워프(warp, 32스레드)** 단위로 묶어 동시에 실행한다. 즉 **모델은 스레드, 실행은 SIMD**인 하이브리드다. AMD는 같은 개념을 **웨이브프런트(wavefront, 64스레드)** 로 부른다. Intel Xe는 SIMD8/16/32를 컴파일러가 선택하고, Apple GPU는 SIMD-group 32, ARM Mali는 워프 4(작은 GPU 특성)다.

이 모델은 두 가지를 동시에 만족시킨다. (1) 셰이더 코드는 **스칼라처럼 보인다** — `let c = a * b + 0.5;`. (2) 하드웨어는 32개 스레드의 같은 명령을 한 사이클에 ALU 32개로 동시 발행한다. 분기는 실행 마스크로 처리(다음 문서). 결과적으로 한 SM은 워프 수십 개를 상주시켜놓고, 메모리를 기다리는 워프와 ALU를 쓰는 워프를 매 사이클 스위치한다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "셰이더의 스레드는 OS 스레드처럼 독립적이다"**

```wgsl
// ❌ 이 두 스레드는 진짜 독립이 아니다 — 같은 워프 안이면 동시에 실행됨
@compute @workgroup_size(64)
fn main(@builtin(global_invocation_id) gid: vec3<u32>) {
  if (gid.x % 2u == 0u) {
    expensiveBranchA();  // 짝수 스레드만
  } else {
    expensiveBranchB();  // 홀수 스레드만
  }
}
```

OS 스레드라면 짝수는 A를, 홀수는 B를 따로 돌면 끝이다. 워프 안에서는 32개 스레드가 동일 IP를 공유하므로 **A를 32개 분 전부 실행한 뒤 B를 또 전부 실행**한다. 두 배 느려진다.

**오해 2: "워크그룹 크기는 아무거나 둬도 된다"**

`@workgroup_size(33)` 같은 값을 쓰면 워프 1개(32스레드)와 워프 1개의 1스레드(31스레드는 비활성) — 두 워프가 필요하다. 워프 점유율이 50%로 떨어지며 ALU의 절반이 노는 사이클이 생긴다. NVIDIA에선 32의 배수, AMD에선 64의 배수가 정석.

**오해 3: "SIMD 인트린식 안 써도 되니까 SIMT가 더 쉽다"**

문법은 쉽지만 **성능 모델은 더 복잡하다**. 같은 코드가 워프 크기에 따라 다르게 동작하고, 워프 안 스레드 사이에는 명시적 동기화 없이도 데이터 의존성이 생긴다(워프 내 셔플, ballot). 이 함정을 모르면 "왜 이 셰이더가 모바일에서 두 배 느리지?" 같은 미스터리에 빠진다.

## ✨ 올바른 이해와 사용

올바른 멘탈 모델은 다음 세 줄이다.

1. **셰이더 한 호출 = 한 스레드 분량 코드**. 정점 셰이더는 정점당 1번, 프래그먼트 셰이더는 픽셀당 1번, 컴퓨트는 `dispatch × workgroup_size`만큼.
2. **하드웨어는 32(또는 64) 스레드를 한 워프로 묶어 동시 실행**한다. 묶음 단위는 프로그래머가 선택할 수 없고 하드웨어가 결정한다(드라이버/벤더 의존).
3. **워프 안 스레드는 lockstep**이다. 분기, 메모리 접근, 워프 셔플 — 전부 워프 단위로 생각해야 한다.

WebGPU/WGSL에서 워프 크기는 직접 노출되지 않는다(이식성 때문). 그래서 워크그룹 크기를 **64**로 두는 게 무난한 기본값이다. 64는 AMD 웨이브프런트와 정확히 일치하고, NVIDIA에서는 워프 2개로 깔끔히 나뉘며, Apple/Intel에서도 점유율이 좋다.

## 🔬 내부 동작 원리

```
            워크그룹 (예: 64 스레드)
   ┌────────────────────────────────────────────┐
   │  워프 0 (스레드 0~31)                       │ ← lockstep
   │  ┌──┬──┬──┬──┬──┬──┬──┬──┬─ ... ─┬──┐     │
   │  │t0│t1│t2│t3│t4│t5│t6│t7│       │t31│   │
   │  └──┴──┴──┴──┴──┴──┴──┴──┴─ ... ─┴──┘     │
   │  워프 1 (스레드 32~63)                      │ ← lockstep
   │  ┌──┬──┬──┬──┬─ ... ─┬──┐                 │
   │  │t32│t33│t34│t35│   │t63│                │
   │  └──┴──┴──┴──┴─ ... ─┴──┘                 │
   └────────────────────────────────────────────┘
           ↓ 같은 SM에 상주
   ┌──────────────────────────────────────────┐
   │  SM (Streaming Multiprocessor)           │
   │  스케줄러 — 매 사이클 ready 워프 선택      │
   │  ALU × 64  (워프 둘을 동시 발행 가능)      │
   │  레지스터 파일 64KB (워프별 분할 보관)     │
   │  공유 메모리 48~96KB (워크그룹 공유)        │
   └──────────────────────────────────────────┘
```

상주 워프 수를 **점유율(occupancy)** 이라 부른다. 점유율이 높으면 한 워프가 메모리를 기다리는 동안 다른 워프가 ALU를 채워 레이턴시를 숨긴다. 점유율은 (1) 워프당 레지스터 사용량, (2) 워크그룹당 공유 메모리 사용량, (3) 워크그룹 크기 — 이 세 가지로 제한된다. 레지스터 많이 쓰는 큰 셰이더는 SM에 워프 8개만 올라가고, 작은 셰이더는 32개가 올라간다.

WGSL 컴퓨트 예제 — 워프 안 셔플로 합산(reduce):

```wgsl
@group(0) @binding(0) var<storage, read_write> data: array<f32>;
var<workgroup> tile: array<f32, 64>;

@compute @workgroup_size(64)
fn reduce(@builtin(local_invocation_id) lid: vec3<u32>,
          @builtin(workgroup_id) wid: vec3<u32>) {
  let idx = wid.x * 64u + lid.x;
  tile[lid.x] = data[idx];
  workgroupBarrier();

  // 트리 리덕션 — 워크그룹 내 합산
  var stride = 32u;
  loop {
    if (stride == 0u) { break; }
    if (lid.x < stride) {
      tile[lid.x] = tile[lid.x] + tile[lid.x + stride];
    }
    workgroupBarrier();
    stride = stride / 2u;
  }

  if (lid.x == 0u) {
    data[wid.x] = tile[0];
  }
}
```

`workgroupBarrier()` 가 있는 이유: 워크그룹은 여러 워프로 구성되므로, 워프 사이의 동기화는 명시적이어야 한다. 같은 워프 내라면 사실 barrier 없이도 lockstep이지만 WGSL은 이식성을 위해 항상 barrier를 강제한다.

## 💻 실험으로 확인하기

`warp-size-probe.html` — 워크그룹 크기를 바꿔가며 처리 시간을 측정해 워프 크기를 간접 추정한다.

```html
<!doctype html>
<meta charset="utf-8">
<title>Workgroup size sweep</title>
<button id="run">Run sweep</button>
<table id="t" border="1" cellpadding="4"></table>
<script type="module">
const sizes = [1, 8, 16, 31, 32, 33, 48, 64, 65, 96, 128, 256];
const N = 1 << 22;

document.getElementById('run').onclick = async () => {
  const adapter = await navigator.gpu.requestAdapter();
  const device = await adapter.requestDevice();

  const buf = device.createBuffer({
    size: N * 4,
    usage: GPUBufferUsage.STORAGE | GPUBufferUsage.COPY_DST | GPUBufferUsage.COPY_SRC,
  });
  device.queue.writeBuffer(buf, 0, new Float32Array(N).map((_, i) => i));

  const table = document.getElementById('t');
  table.innerHTML = '<tr><th>workgroup_size</th><th>ms</th><th>ms / 1M ops</th></tr>';

  for (const size of sizes) {
    const code = `
      @group(0) @binding(0) var<storage, read_write> d: array<f32>;
      @compute @workgroup_size(${size})
      fn main(@builtin(global_invocation_id) gid: vec3<u32>) {
        let i = gid.x;
        if (i >= ${N}u) { return; }
        var v = d[i];
        for (var k = 0u; k < 64u; k = k + 1u) { v = v * 1.0001 + 0.5; }
        d[i] = v;
      }`;
    const module = device.createShaderModule({ code });
    const pipeline = device.createComputePipeline({
      layout: 'auto',
      compute: { module, entryPoint: 'main' },
    });
    const bg = device.createBindGroup({
      layout: pipeline.getBindGroupLayout(0),
      entries: [{ binding: 0, resource: { buffer: buf } }],
    });

    // 워밍업
    for (let w = 0; w < 3; w++) {
      const e = device.createCommandEncoder();
      const p = e.beginComputePass();
      p.setPipeline(pipeline); p.setBindGroup(0, bg);
      p.dispatchWorkgroups(Math.ceil(N / size));
      p.end();
      device.queue.submit([e.finish()]);
    }
    await device.queue.onSubmittedWorkDone();

    const t0 = performance.now();
    for (let r = 0; r < 10; r++) {
      const e = device.createCommandEncoder();
      const p = e.beginComputePass();
      p.setPipeline(pipeline); p.setBindGroup(0, bg);
      p.dispatchWorkgroups(Math.ceil(N / size));
      p.end();
      device.queue.submit([e.finish()]);
    }
    await device.queue.onSubmittedWorkDone();
    const ms = (performance.now() - t0) / 10;

    const row = table.insertRow();
    row.insertCell().textContent = size;
    row.insertCell().textContent = ms.toFixed(2);
    row.insertCell().textContent = (ms * 1e6 / N).toFixed(3);
  }
};
</script>
```

**관찰 포인트**
- `size=1`은 끔찍하다 — 워프 32(또는 64) 자리 중 1만 사용. 점유율 1/32.
- `size=31`과 `size=33`은 `size=32`보다 느릴 가능성 높음 — 워프 경계에 안 맞음.
- 64에서 64의 배수까지가 평탄하다면 AMD/통합 GPU 신호. 32에서 평탄이 시작되면 NVIDIA.
- chrome://tracing → `gpu.GPURenderProcess` 카테고리로 디스패치 시간 확인.
- Spector.js의 컴퓨트 패스 캡처에서 `dispatchWorkgroups` 인자를 점검.

## ⚡ 성능 임팩트

가상 측정(통합 GPU, 1M 원소 × 64 ALU 연산):

| `@workgroup_size` | 워프 점유율 추정 | 실측 ms | 1M ops/ms |
|---:|---:|---:|---:|
| 1 | ~3% | 142.0 | 7,042 |
| 16 | ~50% | 6.8 | 147,058 |
| 31 | ~96% (2워프 중 31활성) | 4.1 | 243,902 |
| 32 | 100% | 3.2 | 312,500 |
| 33 | ~50% (2워프 중 33활성) | 5.9 | 169,491 |
| 64 | 100% | 3.0 | 333,333 |
| 128 | 100% | 3.1 | 322,580 |
| 256 | 95% (레지스터 압박) | 3.4 | 294,117 |

**교훈**: 32나 64를 벗어나면 페널티가 즉시 보인다. 너무 큰 크기는 레지스터 부족으로 점유율이 떨어진다.

## 🤔 트레이드오프

**SIMT의 장점**
- 스칼라 코드 → 자동 SIMD 묶음. 프로그래머 부담 적음.
- 마스킹·분기 컴파일러가 처리.
- 컨텍스트 스위치 비용 0에 가까워 메모리 레이턴시 숨김 강력.

**SIMT의 단점**
- 분기 발산 시 직렬화(다음 문서).
- 워프 크기가 벤더마다 다름 → 한 곳에 최적화한 코드가 다른 곳에서 25% 손해.
- 워프 셔플·voting 같은 고급 기법은 워프 크기를 가정하므로 비이식적.

**SIMD(CPU)와의 차이**
- CPU SIMD: 프로그래머가 8/16-wide 명시. 분기는 직접 마스크. 정렬·꼬리 처리 수동.
- GPU SIMT: 컴파일러가 마스크 생성, 워프 크기 추상화. 그러나 성능을 위해 결국 워프 의식 필요.

**UI 프레임워크에서의 등장**
- **브라우저**: WebGPU `dispatchWorkgroups(x,y,z)`와 `@workgroup_size`. 워프 크기는 숨겨져 있어 64 권장.
- **Compose/Android**: RenderEffect는 내부적으로 컴퓨트 셰이더를 띄우며, AGSL이 이를 컴파일한다. 모바일 GPU(Mali, Adreno)는 워프 크기가 4~64로 매우 다양해서 이식성에 더 신경 써야 한다.
- **SwiftUI/Metal**: `threadgroup_size`와 SIMD-group 32. `simdgroup_*` 인트린식이 워프 셔플에 해당.

## 📌 핵심 정리

- SIMT = "스레드 코드, SIMD 실행". 모델과 실행을 분리.
- 워프(NVIDIA 32) / 웨이브프런트(AMD 64) / SIMD-group(Apple 32) — 같은 개념, 다른 크기.
- 워크그룹 크기는 워프 크기의 배수로 — WebGPU에선 64가 안전한 기본.
- 점유율(occupancy) = 메모리 레이턴시 숨기는 핵심 지표.
- "스레드 독립"이라 착각하지 말 것 — 워프 안은 lockstep.
- CPU SIMD와 GPU SIMT는 비슷해 보이지만 성능 모델은 다르다.

## 🤔 생각해볼 문제

**Q1.** 같은 셰이더가 NVIDIA RTX에서는 빠르고 Apple M2에서는 느린 경우, 워프 크기 관점에서 어떤 패턴을 의심해야 하나?

<details>
<summary>해설</summary>

둘 다 32 워프지만 (a) Apple은 워프 셔플 인트린식이 다르고 (b) 점유율 제약 — 레지스터 파일·공유 메모리 크기가 다르다. 워프 크기가 같다면 의심할 건 레지스터 사용량(M2가 더 작을 수 있음)과 워크그룹당 공유 메모리. 그리고 Metal과 WGSL의 컴파일러 인라이닝 차이.

</details>

**Q2.** `@workgroup_size(1024)` 는 합법이지만 거의 항상 나쁘다. 왜?

<details>
<summary>해설</summary>

(1) 워크그룹 하나가 SM 하나를 거의 독점 — 다른 워크그룹과 인터리브 못 함. (2) 1024 × 스레드당 레지스터가 SM 레지스터 파일을 초과하기 쉬워 점유율 1로 떨어짐. (3) `workgroupBarrier()`가 1024 스레드 전부 기다리게 해 대기 비용 큼. 보통 64~256이 최적.

</details>

**Q3.** "한 워프 안은 lockstep이라 barrier 불필요"는 NVIDIA Volta 이전엔 맞았지만 이후엔 위험하다. 왜?

<details>
<summary>해설</summary>

Volta(2017)부터 NVIDIA는 **독립 스레드 스케줄링(independent thread scheduling)** 을 도입했다. 분기 후 재수렴이 자동이 아니라 명시적 `__syncwarp()` 필요. WGSL은 워프 크기를 추상화하므로 항상 `workgroupBarrier()` 강제 — 이식성과 안정성 양쪽에서 이게 정답.

</details>

---

<div align="center">

[← 이전: GPU가 존재하는 이유](./01-why-gpu-exists.md) | [🏠 홈](../README.md) | [다음: 분기 발산 →](./03-branch-divergence.md)

</div>
