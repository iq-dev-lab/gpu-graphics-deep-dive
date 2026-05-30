# Chapter 5.4. 컴퓨트 셰이더 — GPGPU

> **🎯 핵심 질문**: GPU는 픽셀을 그리려고 만든 장치인데, 왜 이제는 픽셀 없이도 GPU를 쓰는가? 그리고 컴퓨트 셰이더는 어떻게 CPU의 병렬 처리 모델과 다른가?

## 🔍 왜 이게 존재하는가

GPU는 본래 "수백만 픽셀을 동시에 셰이딩"하기 위한 SIMD/SIMT 프로세서다. 셰이더 코어가 수백~수천 개 있고, 각 코어가 같은 명령을 다른 데이터에 적용한다(Single Instruction Multiple Data/Thread). 이 구조는 픽셀뿐 아니라 **어떤 데이터 병렬 작업이든** 빠르게 처리한다.

2007년 NVIDIA CUDA가 이 가능성을 일반 프로그래머에게 열었고("GPU로 일반 연산을 한다"는 GPGPU — General-Purpose computing on GPU 개념의 시작), OpenCL, DirectCompute가 뒤따랐다. 모던 그래픽스 API(Vulkan/Metal/D3D12)는 이 기능을 1급 시민으로 포함했고, WebGPU도 마찬가지다.

**컴퓨트 셰이더**는 "그래픽스 파이프라인 밖에서 실행되는 셰이더"다. 정점-래스터-프래그먼트의 고정된 흐름이 아니라, 사용자가 직접 "이 스레드 그룹을 N×M×K개 띄워서 각 스레드가 이 코드를 실행해"라고 지시한다. 출력은 텍스처나 버퍼에 직접 쓴다.

WebGPU에서 컴퓨트 셰이더가 중요한 이유:
1. **GPU 측 데이터 가공** — 정점 변환, 시뮬레이션, 이미지 처리를 GPU에서 직접. CPU-GPU 왕복 제거.
2. **머신러닝** — 행렬 연산이 GPU 컴퓨트의 자연스러운 작업. WebNN, ONNX Runtime Web 등이 백엔드로 활용.
3. **물리 시뮬레이션** — 파티클, 천 시뮬레이션, 유체.
4. **이미지/비디오 처리** — 필터, 변환, 인코딩 전처리.

WebGL은 컴퓨트 셰이더가 없다(WebGL2도 없다). 그래서 GPGPU 작업을 하려면 "프래그먼트 셰이더로 텍스처에 결과를 쓴다"는 우회 트릭이 필요했다. WebGPU는 이걸 1급으로 만들어준다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "컴퓨트 셰이더는 CPU 스레드처럼 쓰면 되겠지."**

근본적으로 다르다. CPU 스레드는 독립적이고 일이 다를 수 있지만, GPU 컴퓨트 스레드는 **32개(NVIDIA wavefront/warp) 또는 16/32/64개(다른 벤더)가 한 묶음으로 같은 명령을 실행**한다. 분기(branch)가 갈리면 양쪽 다 실행하고 결과만 마스킹한다(divergence 비용).

**오해 2: "워크그룹 크기는 그냥 64나 128로 해두면 되겠지."**

워크그룹 크기는 GPU 점유율(occupancy)과 공유 메모리 사용량을 좌우한다. 너무 작으면 점유율 낮음, 너무 크면 레지스터/공유 메모리 압박. 일반적으로 64~256 사이에서 작업 특성에 맞춰 튜닝한다. WebGPU는 워크그룹당 최대 256 스레드를 보장한다(스펙 최소).

**오해 3: "공유 메모리는 그냥 빠른 변수 저장소"** — 부분적으로 맞지만, 동일 워크그룹 내 스레드끼리만 공유된다. 다른 워크그룹과는 못 나눈다. 그리고 접근 패턴(bank conflict)에 따라 속도가 크게 다르다.

**오해 4: "dispatch 한 번이면 GPU에서 다 끝나니까 비싸지 않겠지."**

dispatch는 빠르지만, **CPU↔GPU 데이터 왕복**은 매우 비싸다. 1MB 결과를 GPU에서 CPU로 가져오는 데 수 밀리초가 걸린다. 컴퓨트 결과를 다음 렌더 패스에서 GPU 측에서 바로 쓰는 것이 좋다.

## ✨ 올바른 이해와 사용

WebGPU에서 컴퓨트 셰이더 작성. 예시로 1024×1024 이미지에 블러를 적용:

**WGSL 셰이더** (`blur.wgsl`):
```wgsl
@group(0) @binding(0) var inputTex: texture_2d<f32>;
@group(0) @binding(1) var outputTex: texture_storage_2d<rgba8unorm, write>;
@group(0) @binding(2) var inputSampler: sampler;

// 워크그룹 크기: 8x8 = 64 스레드 한 묶음
@compute @workgroup_size(8, 8, 1)
fn main(@builtin(global_invocation_id) gid: vec3<u32>) {
    let dims = textureDimensions(inputTex);
    if (gid.x >= dims.x || gid.y >= dims.y) { return; }

    var sum = vec4<f32>(0.0);
    // 3x3 박스 블러
    for (var dy: i32 = -1; dy <= 1; dy = dy + 1) {
        for (var dx: i32 = -1; dx <= 1; dx = dx + 1) {
            let uv = (vec2<f32>(f32(i32(gid.x) + dx), f32(i32(gid.y) + dy)) + 0.5)
                     / vec2<f32>(f32(dims.x), f32(dims.y));
            sum = sum + textureSampleLevel(inputTex, inputSampler, uv, 0.0);
        }
    }
    sum = sum / 9.0;
    textureStore(outputTex, vec2<i32>(i32(gid.x), i32(gid.y)), sum);
}
```

**JavaScript 측**:
```javascript
const module = device.createShaderModule({ code: blurWGSL });
const pipeline = device.createComputePipeline({
    layout: 'auto',
    compute: { module, entryPoint: 'main' },
});

const bindGroup = device.createBindGroup({
    layout: pipeline.getBindGroupLayout(0),
    entries: [
        { binding: 0, resource: inputTexture.createView() },
        { binding: 1, resource: outputTexture.createView() },
        { binding: 2, resource: device.createSampler() },
    ],
});

const encoder = device.createCommandEncoder();
const pass = encoder.beginComputePass();
pass.setPipeline(pipeline);
pass.setBindGroup(0, bindGroup);
// 1024/8 = 128 워크그룹을 x,y 방향으로 디스패치
pass.dispatchWorkgroups(128, 128, 1);
pass.end();
device.queue.submit([encoder.finish()]);
```

핵심 모델: **(워크그룹 수) × (워크그룹 크기) = 총 스레드 수**.
- 디스패치: 128×128×1 = 16384 워크그룹
- 워크그룹 크기: 8×8×1 = 64 스레드
- 총 스레드: 1,048,576 = 1024×1024 픽셀

각 스레드는 자신의 `global_invocation_id`로 어떤 픽셀을 처리할지 결정한다.

**공유 메모리(workgroup memory) 사용**: 같은 워크그룹 내 스레드들이 데이터를 공유하면 메모리 대역폭을 크게 줄일 수 있다. 가우시안 블러 같은 작업은 인접 픽셀이 겹쳐 읽혀서 공유 메모리에 캐싱하면 빠르다.

```wgsl
var<workgroup> tile: array<vec4<f32>, 100>; // 10x10 타일 (8x8 + padding)

@compute @workgroup_size(8, 8, 1)
fn main(
    @builtin(global_invocation_id) gid: vec3<u32>,
    @builtin(local_invocation_id) lid: vec3<u32>,
) {
    // 1) 모든 스레드가 자신의 픽셀 + padding을 공유 메모리에 로드
    // 2) workgroupBarrier() — 모두 로드 끝날 때까지 대기
    // 3) 공유 메모리에서 읽어 블러 계산
    workgroupBarrier();
    // ...
}
```

`workgroupBarrier()`는 동일 워크그룹 내 동기화 지점이다. 모든 스레드가 도달할 때까지 대기한다.

## 🔬 내부 동작 원리

GPU 컴퓨트의 실행 모델은 계층적이다:

```
Dispatch (사용자 호출)
  └── Workgroup (작업 그룹)
        └── Subgroup (= warp/wavefront, 32 또는 16/64 스레드)
              └── Thread (= invocation)
```

- **Subgroup**(혹은 warp/wavefront): 하드웨어가 묶어 실행하는 최소 단위. 같은 명령을 같은 클럭에 실행한다(SIMT). NVIDIA는 32, AMD는 32 또는 64, Apple은 32, Mali는 16.
- **Workgroup**: 사용자가 정의한 묶음. 공유 메모리와 동기화의 단위. 하드웨어는 워크그룹을 하나의 Compute Unit/SM에 할당한다.
- **Dispatch**: 워크그룹들의 집합. 워크그룹들 간에는 직접 동기화가 없다(존재하더라도 매우 비싸다).

분기 발산(divergence):
```wgsl
if (gid.x % 2 == 0) {
    // 짝수 스레드만 실행
} else {
    // 홀수 스레드만 실행
}
```
같은 subgroup 안에서 분기가 갈리면, **양쪽 분기를 다 실행**하고 결과를 마스킹한다. 따라서 분기가 일관된(coherent) 게 빠르다. 픽셀 단위로 다른 분기가 일어나도록 짜면 성능이 절반 이하로 떨어질 수 있다.

메모리 계층:
- **Register**: 스레드별 사적 변수, 매우 빠름.
- **Shared(workgroup) memory**: 워크그룹 내 공유, 빠름(L1 정도).
- **Global memory(buffer/texture)**: 모두 공유, 느림(DRAM).

성능의 핵심은 **글로벌 메모리 접근을 공유 메모리로 캐싱**하는 것이다.

## 💻 실험으로 확인하기

**실험: N-body 시뮬레이션 (간단 버전)**:
```javascript
// 4096개의 입자, 각 입자가 다른 모든 입자로부터 중력을 받음
// 매 프레임 위치 업데이트

const NUM_PARTICLES = 4096;
const positionsA = device.createBuffer({ size: 16 * NUM_PARTICLES, usage: ... });
const positionsB = device.createBuffer({ size: 16 * NUM_PARTICLES, usage: ... });
const velocities = device.createBuffer({ size: 16 * NUM_PARTICLES, usage: ... });
```

```wgsl
@group(0) @binding(0) var<storage, read> posIn: array<vec4<f32>>;
@group(0) @binding(1) var<storage, read_write> posOut: array<vec4<f32>>;
@group(0) @binding(2) var<storage, read_write> vel: array<vec4<f32>>;

@compute @workgroup_size(64)
fn step(@builtin(global_invocation_id) gid: vec3<u32>) {
    let i = gid.x;
    if (i >= arrayLength(&posIn)) { return; }

    var force = vec3<f32>(0.0);
    let myPos = posIn[i].xyz;
    for (var j: u32 = 0u; j < arrayLength(&posIn); j = j + 1u) {
        if (j == i) { continue; }
        let dir = posIn[j].xyz - myPos;
        let dist = length(dir) + 0.01;
        force = force + dir / (dist * dist * dist);
    }
    let dt = 0.016;
    vel[i] = vel[i] + vec4<f32>(force * dt, 0.0);
    posOut[i] = posIn[i] + vel[i] * dt;
}
```

매 프레임 `dispatchWorkgroups(64)` 호출(4096/64=64). CPU에서 이 작업을 하면 16ms 이상 걸리는 게 GPU에서는 1ms도 안 걸린다.

**실험 2: 워크그룹 크기 튜닝**:
같은 작업을 워크그룹 크기 16, 32, 64, 128, 256으로 실행하고 시간 측정. GPU와 작업에 따라 최적값이 다르다.

## ⚡ 성능 임팩트

컴퓨트 셰이더로 가능한 가속 (CPU 단일 코어 대비):
- 행렬 곱셈(1024×1024): 100~500배.
- 이미지 블러(4K): 50~200배.
- N-body(4096 입자): 20~100배.
- FFT(2048 포인트): 30~100배.

단, 다음 조건들이 충족되어야 한다:
- 데이터를 GPU 메모리에 이미 올려두기(왕복 비용 제거).
- 워크그룹 크기를 GPU 점유율에 맞춰 튜닝.
- 분기 발산 최소화.
- 공유 메모리로 글로벌 접근 줄이기.

UI 프레임워크와의 연결: 모바일 GPU에서 **이미지 필터, 블러, 가우시안 글로우** 같은 효과는 컴퓨트 셰이더가 프래그먼트 셰이더보다 빠른 경우가 많다. SwiftUI의 `.blur()`, Compose의 `Modifier.blur()`는 내부적으로 Metal/Vulkan 컴퓨트로 구현된 경우가 많다.

## 🤔 트레이드오프

장점:
- 그래픽스 파이프라인의 고정 구조에 매이지 않음.
- 임의 위치에 쓰기 가능(scattered write).
- 공유 메모리, 그룹 동기화 사용 가능.
- 머신러닝, 시뮬레이션 등 비그래픽스 작업.

단점:
- CPU↔GPU 데이터 전송 비용이 큼.
- 작은 작업에는 적합하지 않음(런치 오버헤드가 작업 시간보다 크다).
- 디버깅이 어려움(printf 없음).
- WebGPU 워크그룹 크기 제한(최대 256, 다이멘션별 64×1×1 등 제약).

언제 쓰면 안 좋은가:
- 작업 단위가 너무 작을 때(64개 미만 항목).
- 결과를 즉시 CPU로 가져와야 할 때.
- 데이터가 순차적 의존성을 가질 때(prefix sum 같은 건 가능하지만 알고리즘이 복잡).

## 📌 핵심 정리

- 컴퓨트 셰이더는 GPU의 SIMT 코어를 **그래픽스 파이프라인 밖에서** 직접 활용하는 방법이다.
- 실행 모델: Dispatch → Workgroup → Subgroup(warp) → Thread의 계층 구조.
- 같은 subgroup 내 스레드는 동일 명령을 실행한다 — **분기 발산은 비싸다**.
- 공유 메모리(workgroup memory)와 `workgroupBarrier()`로 그룹 내 협업.
- 데이터를 GPU에 유지하면서 작업을 체이닝하는 게 성능의 핵심.
- WebGL에는 없는 1급 기능. 이미지 처리, 물리 시뮬레이션, ML 추론 등에 필수.

## 🤔 생각해볼 문제

1. 같은 N-body 시뮬레이션을 CPU 워커 스레드와 GPU 컴퓨트로 구현했을 때, 입자 수가 몇 개 이하면 CPU가 더 빠를까? 그 분기점이 결정되는 요인은?
2. 워크그룹 크기를 1로 설정하면 어떻게 될까? 실행은 되지만 성능이 어떻게 떨어지는가?
3. `workgroupBarrier()` 대신 글로벌 동기화가 필요한 알고리즘(예: prefix sum)은 어떻게 구현해야 하는가?
4. SwiftUI의 `Modifier.blur(radius: 20)`을 컴퓨트 셰이더로 구현한다면, separable Gaussian으로 나누는 게 왜 빠른지 워크로드 관점에서 설명하라.
5. WebGPU 컴퓨트로 머신러닝 추론을 한다고 할 때, 어떤 종류의 모델이 잘 맞고 어떤 게 안 맞을까? (메모리 접근 패턴, 분기 의존성 관점)

---

<div align="center">

[← 이전: 명령 제출 모델](./03-command-submission-model.md) | [🏠 홈](../README.md) | [다음: 네이티브 대조 →](./05-native-backend-mapping.md)

</div>
