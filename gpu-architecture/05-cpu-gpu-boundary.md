# Chapter 1.5. CPU↔GPU 경계 — PCIe·커맨드 버퍼·동기화

> **🎯 핵심 질문**: 한 프레임 안에 GPU에 일을 시키는 행위가 왜 그렇게 비싼가? `draw()` 한 번 호출이 정확히 어디서 시간을 까먹는가?

## 🔍 왜 이게 존재하는가

CPU와 GPU는 별개의 프로세서다. 데스크톱 PC에선 물리적으로 PCIe 케이블로 연결된 두 칩, 모바일에선 SoC 안 다른 IP 블록이다. CPU가 GPU에 "이 셰이더를 이 정점들에 돌려라" 하고 명령을 내릴 때, 그 명령은 메모리에 쓰여지고, 동기화 신호와 함께 GPU에 전달된다. 이 경계가 만드는 비용은 세 가지다.

1. **전송 비용:** CPU↔GPU 메모리 복사. PCIe 4.0 x16 = 32 GB/s. 작은 단위 전송은 setup overhead가 압도.
2. **제출 비용:** 드라이버가 커맨드 버퍼를 빌드, 검증, 큐에 넣는 비용. API 호출당 마이크로초.
3. **동기화 비용:** GPU 작업이 끝나기를 기다리거나, 자원이 준비되기를 GPU가 기다리는 시간. Fence, semaphore, barrier.

UI 프레임워크 비유: React에서 setState 100번 모은 다음 한 번 렌더하는 batching과 같은 원리다. Compose의 recomposition도 같은 화면 안 변화를 모아 한 번에 처리한다. GPU에선 이 batching이 "드로우콜 줄이기"라는 정설 최적화로 나타난다.

WebGPU/Vulkan/Metal/DirectX12 같은 현대 API가 명시적 커맨드 버퍼 모델을 택한 이유가 여기 있다. OpenGL/DirectX11처럼 함수 호출 하나하나가 즉시 GPU에 전달되는 모델은 드라이버가 내부에서 batching을 시도하지만 한계가 있다. 명시적 API는 개발자가 직접 batching 구조를 설계하게 한다.

특히 모바일과 콘솔에서 보편화된 **통합 메모리(Unified Memory Architecture, UMA)** 는 CPU와 GPU가 같은 물리 RAM을 공유한다. PCIe 전송 비용은 0이지만, 제출과 동기화 비용은 여전히 존재한다. Apple Silicon, PS5, Xbox Series, 모바일 SoC가 모두 UMA. 이게 데스크톱과 모바일 그래픽 최적화 전략이 다른 핵심 이유다.

## 😱 흔한 오해 또는 잘못된 사용

오해: "그냥 그릴 때마다 `draw()` 부르면 되는 거 아닌가?", "버퍼는 매번 새로 만들어도 빠를 것 같은데".

다음은 CPU/GPU 경계를 잘못 다룬 패턴이다.

```js
// 안 좋음 — 매 프레임마다 새 버퍼 생성
function render() {
    const positions = new Float32Array(meshData);   // CPU에서 매번 새로
    const buf = device.createBuffer({               // 매 프레임 새 버퍼
        size: positions.byteLength,
        usage: GPUBufferUsage.VERTEX | GPUBufferUsage.COPY_DST
    });
    device.queue.writeBuffer(buf, 0, positions);    // 매 프레임 PCIe 전송

    const enc = device.createCommandEncoder();
    // 객체 1000개를 1000번의 draw로
    for (const obj of scene.objects) {
        const pass = enc.beginRenderPass({...});    // 매 객체 새 패스!
        pass.setPipeline(obj.pipeline);              // 파이프라인 재바인딩
        pass.setBindGroup(0, obj.bindGroup);
        pass.setVertexBuffer(0, buf);
        pass.draw(obj.vertexCount);
        pass.end();
    }
    device.queue.submit([enc.finish()]);
    requestAnimationFrame(render);
}
```

세 가지 문제가 동시에 있다.

1. **매 프레임 버퍼 재생성** → CPU 할당 + GPU 메모리 할당 + PCIe 전송 = 객체당 수십 µs.
2. **객체당 별도 RenderPass** → 패스 시작/끝마다 GPU 상태 플러시. 모바일 TBR에선 타일 캐시 비움.
3. **객체당 별도 draw** → 드라이버가 매번 검증, 파이프라인 상태 전환, 커맨드 빌드. PC 데스크톱에서 약 10~30 µs/콜, 1000번이면 10~30 ms.

또 다른 함정: 매 프레임 GPU 작업 완료를 동기 대기.

```js
// 안 좋음 — 매 프레임 fence로 GPU 완료 대기
device.queue.submit([enc.finish()]);
await device.queue.onSubmittedWorkDone();  // GPU가 끝날 때까지 CPU 멈춤!
nextFrame();
```

이러면 CPU와 GPU가 직렬로 일한다. 의도적으로 파이프라인(pipelining)을 깬다. 한 프레임 = CPU_time + GPU_time이 되어 두 배 느려짐.

## ✨ 올바른 이해와 사용

올바른 멘탈 모델은 다음 세 가지다.

**1. 자원은 한 번 만들고 재사용한다.** 정점 버퍼, 텍스처, 파이프라인은 초기화 시 생성. 매 프레임 새로 만들지 않는다. 동적 데이터는 큰 ring buffer 하나에 오프셋으로 관리.

**2. 드로우콜을 묶는다(batching, instancing).** 같은 셰이더로 그리는 객체 1000개는 1번의 `drawIndirect` 또는 `drawInstanced`로 처리. 객체별 데이터는 storage buffer로 GPU에 미리 올린다.

**3. CPU와 GPU를 파이프라인한다.** CPU는 프레임 N+1의 커맨드를 빌드하면서 GPU는 프레임 N을 실행한다. 동기화는 최소한, 보통 2~3 프레임 지연 허용.

좋은 코드는 다음 모양이다.

```js
// 초기화 시 한 번
const vbuf = device.createBuffer({
    size: maxVertices * 12,
    usage: GPUBufferUsage.VERTEX | GPUBufferUsage.COPY_DST
});
const instanceBuf = device.createBuffer({
    size: maxInstances * 64,
    usage: GPUBufferUsage.STORAGE | GPUBufferUsage.COPY_DST
});

// 매 프레임
function render() {
    // 1. 인스턴스 데이터만 작은 영역에 쓰기 (PCIe 미니멈)
    device.queue.writeBuffer(instanceBuf, 0, instanceData);

    // 2. 한 RenderPass 안에 모든 draw
    const enc = device.createCommandEncoder();
    const pass = enc.beginRenderPass({
        colorAttachments: [{
            view: ctx.getCurrentTexture().createView(),
            loadOp: 'clear', storeOp: 'store',
            clearValue: { r:0, g:0, b:0, a:1 }
        }]
    });
    pass.setPipeline(pipeline);
    pass.setBindGroup(0, sceneBG);
    pass.setVertexBuffer(0, vbuf);
    pass.draw(vertexCount, instanceCount);   // 1번의 호출로 1000개 객체
    pass.end();

    // 3. 완료 대기 없이 제출 — CPU는 다음 프레임으로
    device.queue.submit([enc.finish()]);
    requestAnimationFrame(render);
}
```

WebGPU는 내부적으로 더블 또는 트리플 버퍼링으로 GPU 작업이 끝나기 전 CPU가 다음 프레임을 준비할 수 있게 한다.

## 🔬 내부 동작 원리

CPU↔GPU 경계의 구조를 따라가 보자.

```text
[ Application (브라우저, 게임, Compose 런타임) ]
        │  WebGPU/Vulkan/Metal API 호출
        ▼
[ User-space Driver ]
        │  - 커맨드 검증
        │  - 셰이더 컴파일 (SPIR-V → 벤더 ISA)
        │  - 커맨드 버퍼 메모리 작성
        ▼
[ Kernel-space Driver ]   ← syscall / IOCTL 비용
        │  - GPU 메모리 매핑
        │  - 워크큐에 제출
        ▼
[ MMIO write → GPU Doorbell ]
        │  - "큐에 새 작업 있음" 신호
        ▼
[ GPU Front-end (Command Processor) ]
        │  - 커맨드 디코드
        │  - 의존성 해소 (fence wait)
        │  - SM/CU에 디스패치
        ▼
[ SM / Compute Unit 실행 ]
        │
        ▼
[ Fence signal → 다음 작업 unlock ]
```

**커맨드 버퍼.** WebGPU에서 `commandEncoder.finish()`가 만드는 GPUCommandBuffer는 사실상 "GPU가 직접 읽을 수 있는 명령어 스트림"의 wrapping이다. 안에는 파이프라인 상태 변경, 메모리 barrier, 디스패치/드로우 명령이 바이너리로 저장된다.

GPU에는 보통 여러 큐가 있다.

- **Graphics queue:** 정점/픽셀 셰이더, 텍스처 샘플링 등 그래픽 파이프라인.
- **Compute queue:** 컴퓨트 셰이더 전용. 그래픽과 병렬 실행 가능.
- **Copy/Transfer queue:** DMA 전용. CPU↔GPU/GPU↔GPU 메모리 복사.

이 큐들은 독립적으로 실행되어 진정한 비동기 처리가 가능. 잘 설계된 엔진은 컴퓨트로 다음 프레임의 컬링을 하면서 동시에 그래픽으로 현재 프레임을 그린다.

**Fence와 semaphore.**

```text
시간 →
GPU Graphics: ─[Frame N draw]────[Frame N+1 draw]─
                     │                  ↑
                     ▼                  │
                  fence signal      fence wait
GPU Compute : ──────[Compute pass]──────
CPU         : ─[Build N+1]─[Build N+2]─[Build N+3]─
```

Fence는 "이 작업이 끝났음"을 알리는 신호. CPU 또는 다른 GPU 작업이 wait할 수 있다. Semaphore는 GPU 큐 간 동기화에 쓰인다. 잘못 쓰면 stall이 누적된다.

**파이프라인 단계와 경계 비용.**

```text
1. Vertex Buffer 업로드   : CPU→GPU 전송 (큰 메시는 한 번, 동적 메시는 매 프레임)
2. Uniform/Constant 업로드 : 매 드로우콜마다, 매우 작아도 비용 있음
3. Draw call 제출          : 드라이버 검증 + 커맨드 빌드
4. GPU 실행                 : 셰이더 + 메모리
5. Frame buffer present     : 합성기에 제출 (vsync 동기화)
6. CPU read-back            : GPU→CPU (있다면 가장 비쌈)
```

**UMA vs 분리 메모리.** Apple Silicon은 CPU와 GPU가 같은 LPDDR5를 공유. 같은 가상 주소를 매핑할 수 있고, `MTLResource` 생성 시 데이터 복사 없이 GPU가 직접 참조. 대신 캐시 일관성(coherence)을 위해 명시적 동기화가 필요. Metal은 `StorageMode.shared`로 표시.

데스크톱 NVIDIA/AMD는 dedicated VRAM. CPU에서 GPU로 가는 데이터는 PCIe 전송 또는 ReBAR(Resizable BAR)로 매핑. PCIe 4.0 x16 ≈ 32 GB/s가 천장.

```text
시스템 비교:

[Discrete GPU 데스크톱]
CPU ── DDR5 RAM (50 GB/s)
 │
 PCIe 4.0 x16 (32 GB/s 이론, 25 GB/s 실측)
 │
GPU ── VRAM GDDR6X (1000 GB/s)

[Apple Silicon UMA]
CPU ──┐
       ├── Unified LPDDR5 (200 GB/s, 한 풀)
GPU ──┘

[모바일 SoC]
CPU ──┐
NPU ──┤─── LPDDR5 (50~70 GB/s)
GPU ──┘    ↑ 좁은 대역폭을 셋이 공유
```

## 💻 실험으로 확인하기

드로우콜 수에 따른 프레임타임 변화를 측정한다.

```html
<canvas id="c" width="800" height="600"></canvas>
<label>객체 수: <input id="n" type="range" min="1" max="2000" value="100"></label>
<span id="out"></span>
<script type="module">
const canvas = document.getElementById('c');
const adapter = await navigator.gpu.requestAdapter();
const device = await adapter.requestDevice();
const ctx = canvas.getContext('webgpu');
const format = navigator.gpu.getPreferredCanvasFormat();
ctx.configure({ device, format, alphaMode: 'opaque' });

const triangleVerts = new Float32Array([
    0, 0.05, 0.05, -0.05, -0.05, -0.05
]);
const vbuf = device.createBuffer({ size: triangleVerts.byteLength,
    usage: GPUBufferUsage.VERTEX | GPUBufferUsage.COPY_DST });
device.queue.writeBuffer(vbuf, 0, triangleVerts);

const shader = device.createShaderModule({ code: `
struct Push { offset : vec2<f32> };
@group(0) @binding(0) var<uniform> push : Push;

@vertex
fn vs(@location(0) p : vec2<f32>) -> @builtin(position) vec4<f32> {
    return vec4<f32>(p + push.offset, 0.0, 1.0);
}
@fragment
fn fs() -> @location(0) vec4<f32> { return vec4<f32>(1.0, 0.5, 0.2, 1.0); }`});

const pipeline = device.createRenderPipeline({
    layout: 'auto',
    vertex: { module: shader, entryPoint: 'vs',
        buffers: [{ arrayStride: 8, attributes: [{ shaderLocation: 0, offset: 0, format: 'float32x2' }] }] },
    fragment: { module: shader, entryPoint: 'fs', targets: [{ format }] },
    primitive: { topology: 'triangle-list' }
});

// 객체별로 별도 uniform buffer + bind group 만들어둠 (최악 케이스 모사)
const buffers = [];
const bgs = [];
for (let i = 0; i < 2000; i++) {
    const u = device.createBuffer({ size: 32,
        usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST });
    device.queue.writeBuffer(u, 0, new Float32Array([
        Math.random()*2-1, Math.random()*2-1, 0, 0 ]));
    buffers.push(u);
    bgs.push(device.createBindGroup({
        layout: pipeline.getBindGroupLayout(0),
        entries: [{ binding: 0, resource: { buffer: u } }]
    }));
}

let nObjects = 100;
document.getElementById('n').oninput = e => { nObjects = +e.target.value; };

const frameTimes = [];
function frame() {
    const t0 = performance.now();
    const enc = device.createCommandEncoder();
    const pass = enc.beginRenderPass({
        colorAttachments: [{
            view: ctx.getCurrentTexture().createView(),
            clearValue: { r:0, g:0, b:0, a:1 },
            loadOp: 'clear', storeOp: 'store'
        }]
    });
    pass.setPipeline(pipeline);
    pass.setVertexBuffer(0, vbuf);
    for (let i = 0; i < nObjects; i++) {
        pass.setBindGroup(0, bgs[i]);
        pass.draw(3);
    }
    pass.end();
    device.queue.submit([enc.finish()]);
    frameTimes.push(performance.now() - t0);
    if (frameTimes.length > 60) frameTimes.shift();
    const avg = frameTimes.reduce((a,b)=>a+b,0) / frameTimes.length;
    document.getElementById('out').textContent =
        `${nObjects} objects, ${avg.toFixed(2)} ms/frame`;
    requestAnimationFrame(frame);
}
frame();
</script>
```

전형적 결과: 100개 → 0.4 ms, 1000개 → 3.2 ms, 2000개 → 6.5 ms. **드로우콜 수와 거의 선형**이며, GPU 실제 픽셀 작업은 미미. 이걸 instancing(`pass.draw(3, nObjects)`)으로 바꾸면 2000개도 0.3 ms로 떨어진다. **20배 차이.**

`chrome://tracing` 또는 Chrome Performance 탭에서 "GPU" 트랙과 "CompositorTileWorker"를 보면 CPU 빌드 시간과 GPU 실행 시간이 분리되어 보인다. RenderDoc/Xcode Capture로 보면 드로우콜 리스트가 통째로 나옴.

## ⚡ 성능 임팩트

| 패턴 | 1000 객체 프레임타임 |
|---|---|
| 1000 draws + 1000 bind groups | 12.0 ms |
| 1000 draws + 1 bind group (dynamic offset) | 4.5 ms |
| 1 drawInstanced(1000) | 0.4 ms |
| 1 drawIndirect (GPU-driven) | 0.3 ms |
| Indirect + frustum culling on GPU | 0.5 ms (객체 +10000 가능) |

**실제 게임 사례.** Doom Eternal은 indirect draw + GPU compute culling으로 8000+ 객체를 1ms 안에 그린다. 같은 객체 수를 OpenGL 스타일로 그리면 80+ ms.

**UI 프레임워크 사례.** Flutter Impeller가 도입된 핵심 이유 중 하나가 "Skia가 매 프레임 셰이더를 컴파일하며 스톨"을 해결하기 위함이었다. 셰이더 컴파일은 API 호출로 표현되지만, 내부적으로 드라이버가 IR → ISA 변환을 동기적으로 한다. 첫 프레임 jank의 원인.

**모바일 vs 데스크톱.** 모바일은 드로우콜당 오버헤드가 데스크톱보다 크다(보수적 드라이버 + 작은 캐시). 그래서 모바일 게임은 보통 드로우콜 300~500 이하로 설계. 데스크톱은 2000+도 가능.

## 🤔 트레이드오프

1. **Indirect draw vs CPU 컬링.** GPU에서 컬링하면 드로우콜 수가 줄지만 셰이더 복잡도가 늘고, 디버깅 어려워짐. 작은 씬은 CPU 컬링이 더 단순/빠름.

2. **큰 ring buffer vs 작은 다발.** 큰 버퍼 한 개로 모든 동적 데이터 처리는 메모리 효율 좋지만, lifetime 관리/동기화가 복잡. 다발 관리는 직관적이지만 fragmentation.

3. **명시적 API vs 추상화.** WebGPU/Vulkan은 비싸지만 빠름. WebGL/OpenGL은 쉽지만 드라이버 오버헤드 큼. 신생 프로젝트는 WebGPU, 레거시/저사양 호환은 WebGL.

4. **UMA의 함정.** "복사가 없으니 그냥 쓰면 빠르다"가 아니다. 캐시 일관성, 페이지 폴트, CPU/GPU 간 메모리 컨트롤러 경합. Apple Metal의 `ManagedStorage` vs `SharedStorage` 선택이 성능을 바꾼다.

5. **동기 vs 비동기.** read-back은 어쩔 수 없을 때만. 가능하면 GPU 안에서 의사결정을 끝내고 결과만 그린다.

## 📌 핵심 정리

- 경계 비용 = 전송 + 제출 + 동기화. PCIe 없는 UMA도 후자 둘은 그대로.
- 드로우콜은 CPU 비용. 객체 수 ≠ 드로우콜 수가 되도록 instancing/batching.
- 자원은 초기화 시 1번 생성, 매 프레임 재사용.
- CPU/GPU 파이프라이닝 — GPU 완료 대기로 CPU를 멈추지 말라.
- 큐는 graphics/compute/copy 독립 — 병렬 활용.
- Fence/semaphore는 최소한으로, 의존성 그래프를 명확히 그려라.
- 모바일 TBR은 RenderPass 분할이 비싸다 — 한 패스로 모아라.

## 🤔 생각해볼 문제

**Q1.** `await device.queue.onSubmittedWorkDone()`을 매 프레임 호출하면 60fps가 깨지는 이유는?

해설: 이 호출은 제출된 모든 GPU 작업이 끝날 때까지 CPU를 멈춘다. CPU와 GPU가 직렬화되어 한 프레임 = max(CPU, GPU)가 아니라 CPU + GPU가 된다. 보통 CPU 5ms + GPU 12ms = 17ms로 60fps(16.67ms) 마진을 넘긴다. 더 큰 문제는 다음 프레임 CPU 빌드가 GPU 작업 동안 시작될 수 없어 파이프라이닝이 깨진다. 디버깅용으로만 사용.

**Q2.** Apple Silicon UMA에서도 `writeBuffer` 호출이 의미가 있는가?

해설: 있다. UMA여도 CPU와 GPU는 같은 메모리에 동시 접근하면 캐시 일관성 문제가 생긴다. Metal은 `MTLResourceStorageModeShared`로 명시한 자원만 CPU 쓰기 + GPU 읽기를 즉시 보장한다. WebGPU `writeBuffer`는 내부적으로 staging buffer + 일관성 동기화를 수행. 무료가 아니라 PCIe보다 훨씬 싼 정도다.

**Q3.** Browser Compositor는 어떻게 60fps를 유지하는가? 메인 스레드 자바스크립트가 100ms 걸려도 스크롤이 부드러운 이유는?

해설: Browser는 layer tree를 GPU 텍스처로 캐싱한 뒤, 컴포지터 스레드가 별도 프로세스에서 그 텍스처를 변환/합성한다. 메인 스레드 JS가 멈춰도 컴포지터는 자기 큐로 GPU에 transform 명령을 계속 보낸다. 단, 새 콘텐츠가 필요하면(레이어 안쪽 변경) 결국 메인 스레드 페인트가 필요해 다시 동기 의존. `will-change: transform`과 `contain` CSS는 이 의존을 끊는 힌트다. Compose의 `graphicsLayer`, SwiftUI의 `drawingGroup`, Flutter의 `RepaintBoundary`가 모두 같은 원리.

---

<div align="center">

[← 이전: 메모리 계층과 대역폭](./04-memory-hierarchy-bandwidth.md) | [🏠 홈](../README.md) | [다음: 파이프라인 전체 조망 →](../graphics-pipeline/01-pipeline-overview.md)

</div>
