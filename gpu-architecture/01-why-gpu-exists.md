# Chapter 1.1. GPU가 존재하는 이유

> **🎯 핵심 질문**: "픽셀 200만 개에 같은 연산"이라는 워크로드가 왜 GPU라는 별도의 칩을 만들었고, 처리량과 지연시간은 왜 같은 트랜지스터 예산으로 동시에 최적화될 수 없는가?

## 🔍 왜 이게 존재하는가

1990년대 중반까지 3D 그래픽은 CPU의 일이었다. Quake(1996)의 소프트웨어 렌더러는 펜티엄 한 개에서 정점 변환, 래스터화, 텍스처 샘플링, 깊이 테스트, 픽셀 셰이딩을 전부 수행했다. 320×240 해상도에 30fps도 빠듯했다. 1080p × 60fps는 초당 약 **1.24억 픽셀**을 처리해야 하고, 각 픽셀마다 텍스처 페치 수 회, ALU 연산 수십 회가 필요하다. 단일 명령 흐름으로는 GHz를 아무리 올려도 따라가지 못한다.

CPU와 GPU의 분기점은 "이 워크로드가 데이터 병렬인가?"에서 갈렸다. CPU가 다루는 코드는 보통 **분기 의존성이 강하고**, 다음 명령이 이전 명령의 결과를 기다리며(데이터 의존성), 한 작업의 끝까지 가는 지연시간을 줄이는 게 사용자 경험을 결정한다(키 입력 → 화면 응답). 반면 픽셀 셰이더는 **이웃 픽셀과 거의 독립적**이며, 한 픽셀이 16ms 안에만 끝나면 되고, 200만 픽셀이 동시에 진행되는 게 자연스럽다.

이 차이가 트랜지스터 예산 분배를 바꿨다. CPU는 한 스레드의 지연을 줄이기 위해 거대한 분기 예측기, 비순차 실행(OoO) 엔진, 깊은 캐시 계층, 큰 L1·L2를 코어당 쌓는다. 그래서 한 코어가 수억 개 트랜지스터를 차지하고, 다이에 16~32코어가 한계다. GPU는 같은 면적에 **작고 단순한 코어를 수천 개** 깔고, 캐시 미스가 나면 다른 워프로 컨텍스트 스위칭해 ALU를 놀리지 않는다. 처리량 기계와 지연시간 기계는 같은 다이 안에서 공존할 수 없을 만큼 설계 철학이 정반대다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "GPU는 그냥 빠른 CPU다"**

```js
// ❌ 잘못된 멘탈 모델
// "GPU는 CPU보다 빠르니까 모든 걸 GPU로 보내면 된다"
for (const item of items) {
  await runOnGPU(item); // 항목 1개씩 GPU에 보냄
}
```

GPU 코어 하나는 동급 세대 CPU 코어보다 **느리다**. 클럭은 절반(1~2GHz), 분기 예측은 약하고, 단일 스레드 IPC는 한참 낮다. GPU의 빠름은 "한 번에 1만 개 스레드"에서 나온다. 항목 1개씩 보내면 GPU가 가진 모든 장점이 사라진다.

**오해 2: "GPU 가속 = `requestAnimationFrame` 안에서 뭔가 그리는 것"**

웹 개발에서 "GPU 가속"이라는 말은 종종 `transform: translateZ(0)` 같은 CSS 트릭으로 끝난다. 이건 합성(compositing)을 GPU 레이어로 올린다는 뜻이지, 셰이더가 의미 있게 일하는 게 아니다. 실제 셰이더 워크로드(파티클, 컴퓨트 시뮬레이션, 후처리)와는 다른 레이어의 이야기다.

**오해 3: "CPU 일을 다 GPU로 옮기면 빨라진다"**

CPU↔GPU 전송 비용(PCIe, 커맨드 버퍼 제출)이 작업량을 압도하면 더 느려진다. 짧은 작업은 CPU에 남기는 게 맞다. 손익분기는 보통 "스레드 수 × 작업당 ALU 수 > 수만" 정도다.

## ✨ 올바른 이해와 사용

GPU는 **렌더 파이프라인의 정점 단계, 래스터 단계, 프래그먼트 단계, 그리고 컴퓨트 단계**에서 각각 다른 형태의 SIMT 병렬을 수행하는 처리량 기계다. "GPU가 그린다"가 아니라 다음과 같이 단계를 지목해야 한다.

- **정점 셰이더(vertex shader)**: 정점 수만큼 스레드가 떠서 좌표를 변환한다. 정점 수가 적으면 GPU가 놀고, CPU 제출 비용이 지배한다.
- **래스터라이저(rasterizer)**: 고정 함수 하드웨어. 셰이더가 아니다. 삼각형 → 픽셀 커버리지 변환.
- **프래그먼트 셰이더(fragment shader)**: 픽셀(정확히는 프래그먼트) 수만큼 스레드가 떠서 색을 계산. 여기서 진짜 병렬이 폭발한다.
- **컴퓨트 셰이더(compute shader)**: 그래픽 파이프라인 밖에서 임의 워크그룹을 실행. 시뮬레이션·이미지 처리.

CPU는 이 사이에 **드로우 콜(draw call) 제출, 상태 변경, 버퍼 업로드**를 담당하며, 한 프레임의 "지휘자" 역할이다. CPU가 16ms 안에 콜 시퀀스를 다 못 만들면 GPU는 그래도 놀고, GPU가 못 그리면 CPU가 백버퍼 스왑을 못 한다. 둘은 파이프라인되어 있고, 어느 쪽도 다른 쪽을 대신할 수 없다.

## 🔬 내부 동작 원리

CPU와 GPU의 다이 면적 분배를 단순화하면 다음과 같다.

```
CPU 코어 1개 (단순화)              GPU SM/CU 1개 (단순화)
┌──────────────────────┐           ┌──────────────────────┐
│  분기 예측기  (대)    │           │  스케줄러 (소)        │
│  OoO 엔진     (대)    │           │  ALU × 64~128        │
│  L1 캐시      (대)    │           │  레지스터 파일 (대)   │
│  ALU × 4~8           │           │  공유 메모리          │
│  L2 캐시      (대)    │           │  텍스처 유닛          │
└──────────────────────┘           └──────────────────────┘
   ~수억 트랜지스터                    ~수천만 트랜지스터
   다이에 16~32개                      다이에 60~140개
```

처리량 모델은 **레이턴시 히딩(latency hiding)** 위에 선다. 메모리 접근이 400사이클 걸린다면, CPU는 OoO·프리페치로 지연을 메우려 하고, GPU는 그냥 **다른 워프로 즉시 전환**한다. 한 SM에 워프 32~64개가 상주하면 한 워프가 메모리를 기다리는 동안 다른 워프가 ALU를 쓴다. 컨텍스트 스위치 비용이 0에 가깝다(레지스터 파일이 워프별로 통째로 할당되어 있기 때문).

작은 WebGPU 컴퓨트 예제로 데이터 병렬 형태를 보자.

```wgsl
// 100만 개의 부동소수 배열을 모두 제곱한다
@group(0) @binding(0) var<storage, read_write> data: array<f32>;

@compute @workgroup_size(64)
fn main(@builtin(global_invocation_id) gid: vec3<u32>) {
  let i = gid.x;
  if (i >= arrayLength(&data)) { return; }
  data[i] = data[i] * data[i];
}
```

이 셰이더는 `dispatch(ceil(N/64), 1, 1)`로 호출되면 N개의 스레드가 사실상 동시에 뜬다. 같은 일을 CPU로 하면 `for` 루프 100만 번 또는 SIMD 25만 번이지만, 어느 쪽이든 단일 명령 흐름을 거친다.

## 💻 실험으로 확인하기

`gpu-vs-cpu.html` — 같은 연산을 CPU와 GPU에서 돌려 시간을 비교한다.

```html
<!doctype html>
<meta charset="utf-8">
<title>GPU vs CPU throughput</title>
<button id="run">Run</button>
<pre id="out"></pre>
<script type="module">
const N = 1 << 22; // 약 419만 원소
const out = document.getElementById('out');

document.getElementById('run').onclick = async () => {
  // --- CPU 경로 ---
  const cpuArr = new Float32Array(N).map((_, i) => i * 0.001);
  const t0 = performance.now();
  for (let i = 0; i < N; i++) cpuArr[i] = cpuArr[i] * cpuArr[i];
  const cpuMs = performance.now() - t0;

  // --- GPU 경로 ---
  if (!navigator.gpu) { out.textContent = 'WebGPU 미지원'; return; }
  const adapter = await navigator.gpu.requestAdapter();
  const device = await adapter.requestDevice();

  const gpuArr = new Float32Array(N).map((_, i) => i * 0.001);
  const buf = device.createBuffer({
    size: gpuArr.byteLength,
    usage: GPUBufferUsage.STORAGE | GPUBufferUsage.COPY_SRC | GPUBufferUsage.COPY_DST,
  });
  device.queue.writeBuffer(buf, 0, gpuArr);

  const module = device.createShaderModule({ code: `
    @group(0) @binding(0) var<storage, read_write> data: array<f32>;
    @compute @workgroup_size(64)
    fn main(@builtin(global_invocation_id) gid: vec3<u32>) {
      let i = gid.x;
      if (i >= arrayLength(&data)) { return; }
      data[i] = data[i] * data[i];
    }`,
  });
  const pipeline = device.createComputePipeline({
    layout: 'auto',
    compute: { module, entryPoint: 'main' },
  });
  const bg = device.createBindGroup({
    layout: pipeline.getBindGroupLayout(0),
    entries: [{ binding: 0, resource: { buffer: buf } }],
  });

  const t1 = performance.now();
  const enc = device.createCommandEncoder();
  const pass = enc.beginComputePass();
  pass.setPipeline(pipeline);
  pass.setBindGroup(0, bg);
  pass.dispatchWorkgroups(Math.ceil(N / 64));
  pass.end();
  device.queue.submit([enc.finish()]);
  await device.queue.onSubmittedWorkDone();
  const gpuMs = performance.now() - t1;

  out.textContent =
    `N=${N}\nCPU: ${cpuMs.toFixed(2)} ms\nGPU(incl. submit): ${gpuMs.toFixed(2)} ms`;
};
</script>
```

**측정 시나리오**
- N을 `1<<14`, `1<<18`, `1<<22`로 바꾸며 손익분기를 찾는다. 작은 N에서는 GPU가 더 느릴 것이다(제출 비용).
- `chrome://tracing` → `gpu` 카테고리로 커맨드 버퍼 제출 타임라인을 본다.
- Spector.js로 캡처하면 컴퓨트 디스패치 1개와 버퍼 쓰기/읽기가 보인다.

## ⚡ 성능 임팩트

`x * x` (단순 제곱) 워크로드의 대략적 측정(가상 수치, M2 Mac, Chrome 124 기준 추정).

| N | CPU `for` (ms) | CPU SIMD WASM (ms) | GPU 컴퓨트 (ms, 제출 포함) | GPU 순수 ALU (µs 추정) |
|---|---:|---:|---:|---:|
| 16,384 | 0.5 | 0.15 | 1.8 | ~5 |
| 262,144 | 7.2 | 2.1 | 2.1 | ~80 |
| 4,194,304 | 115 | 32 | 4.6 | ~1,200 |

- 작은 N에서 GPU는 **느리다**. 제출·동기화가 ALU 시간을 압도.
- 큰 N에서 GPU는 CPU 단일 스레드 대비 **20~25배**, SIMD 대비 **6~7배** 빠르다.
- "GPU = 항상 빠름"이 아니라 **N이 충분히 클 때만** 처리량이 이긴다.

## 🤔 트레이드오프

| 축 | CPU | GPU |
|---|---|---|
| 한 작업 지연시간 | 매우 짧음 (수십 ns) | 길음 (제출 + 디스패치 수백 µs~ms) |
| 처리량 | 코어당 수십 GFLOPS | 칩 전체 수십 TFLOPS |
| 분기 코드 | 강함 (예측·OoO) | 약함 (워프 발산 페널티) |
| 캐시 친화 비정형 접근 | 강함 | 약함 (coalesced 필요) |
| 프로그래밍 모델 | 임의 스레딩, 잠금 | 워크그룹·동기화 제한 |

벤더 간 차이도 있다. NVIDIA(워프 32), AMD(웨이브프런트 64), Apple(SIMD-group 32)이 같은 SIMT 철학을 공유하지만 워프 크기와 스케줄러 세부가 다르다. 이게 셰이더 코드 한 줄에서 성능 차이를 만들기도 한다(다음 문서 참조).

## 📌 핵심 정리

- GPU는 "같은 연산을 수백만 데이터에" 적합한 **처리량 기계**.
- CPU는 "복잡한 분기를 한 데이터에 빠르게"에 적합한 **지연시간 기계**.
- 트랜지스터 예산의 분배가 정반대 — 둘 다 살아남는 이유.
- GPU 가속의 손익분기는 "스레드 수 × ALU/스레드 > 제출 비용".
- "GPU로 옮기면 빠르다"는 거짓 — 작은 워크로드는 더 느려진다.
- 파이프라인 단계(정점/래스터/프래그먼트/컴퓨트)를 항상 명시할 것.

## 🤔 생각해볼 문제

**Q1.** N=1024에서 GPU가 CPU보다 느린 이유를 트랜지스터 예산 관점에서 설명하라.

<details>
<summary>해설</summary>

N=1024는 워프 32개 분량으로, GPU SM 하나도 다 못 채운다. 디스패치 제출, 커맨드 버퍼 빌드, PCIe(또는 IOMMU) 전송에 수백 µs가 들고, ALU가 1024 × `x*x`를 처리하는 데는 사실상 수 µs. 결과적으로 GPU는 99% 이상을 "준비"에 쓴다. CPU는 컨텍스트 전환 없이 즉시 시작하므로 짧은 작업에서 이긴다.

</details>

**Q2.** CPU 분기 예측이 강한 게 GPU에서는 왜 의미 없는가?

<details>
<summary>해설</summary>

GPU는 워프 단위(32~64스레드)로 같은 명령을 동시에 실행한다. 한 스레드만 분기를 다르게 타도 워프 전체가 양쪽 경로를 직렬로 돌아야 한다(다음 문서). 분기 "예측"이 맞고 틀리고가 아니라, **워프 안에서 분기 일치 여부**가 성능을 결정한다. 그래서 GPU는 큰 예측기 대신 큰 레지스터 파일과 많은 워프를 둔다.

</details>

**Q3.** 통합 메모리(UMA) GPU(Apple M 시리즈)는 PCIe 비용이 없는데, 그럼 모든 워크로드를 GPU로 보내도 되는가?

<details>
<summary>해설</summary>

UMA는 **전송**을 없애지만 **디스패치 비용**과 **워프 채우기 비용**은 그대로다. 1024개 원소 같은 작은 작업은 여전히 손해다. 또 UMA는 CPU와 GPU가 같은 메모리 컨트롤러를 공유하므로, CPU의 캐시 미스가 GPU 대역폭에 영향을 준다(반대도). 분리된 VRAM이 사라진 게 아니라 다른 트레이드오프로 옮겨갔을 뿐.

</details>

---

<div align="center">

[🏠 홈](../README.md) | [다음: SIMT 실행 모델 →](./02-simt-warp-wavefront.md)

</div>
