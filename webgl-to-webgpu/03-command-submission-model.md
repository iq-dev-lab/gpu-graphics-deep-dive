# Chapter 5.3. 명령 제출 모델 — 커맨드 인코더

> **🎯 핵심 질문**: WebGPU는 왜 `GPUCommandEncoder`라는 중간 단계를 만들고, `queue.submit()`로 한꺼번에 보내라고 하는가? 즉시 보내지 않고 모았다가 보내는 게 왜 빠른가?

## 🔍 왜 이게 존재하는가

WebGL에서는 `gl.drawArrays()`를 호출하는 순간 "GPU에게 명령을 보낸다"고 느낀다. 사실 드라이버 내부에서는 버퍼링이 일어나지만, API 사용자 입장에서는 즉시 실행 모델(immediate mode)처럼 보인다. 호출 순서대로 처리되고, 호출과 GPU 실행 사이의 시간 갭이 추상화되어 있다.

WebGPU는 이 환상을 걷어낸다. 명령은 **커맨드 인코더(GPUCommandEncoder)** 라는 별도 객체에 차곡차곡 쌓는다. 인코더는 `finish()`를 호출하면 **커맨드 버퍼(GPUCommandBuffer)** 라는 불변 객체가 된다. 이 버퍼를 `device.queue.submit([cmdBuffer])`로 GPU 큐에 제출해야 비로소 GPU가 실행한다.

왜 이렇게 복잡하게? 세 가지 이유다.
1. **CPU/GPU 비동기성을 정직하게 노출** — GPU는 CPU와 별개 프로세서다. 명령을 "큐에 제출"한다는 표현이 실제 동작과 맞다.
2. **드라이버 오버헤드 통합** — 커맨드 버퍼를 모아서 한 번에 제출하면, 드라이버는 한 번의 syscall로 여러 명령을 GPU에 보낸다. 100번의 작은 제출보다 1번의 큰 제출이 훨씬 싸다.
3. **멀티스레드 인코딩** — 인코더가 독립 객체이므로, 여러 워커 스레드에서 동시에 인코더를 만들고 메인 스레드는 제출만 하면 된다. WebGL의 단일 컨텍스트 모델로는 불가능.

이 모델은 Vulkan의 `VkCommandBuffer`, Metal의 `MTLCommandBuffer`, D3D12의 `ID3D12CommandList`를 그대로 따랐다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "encoder.finish() 호출하면 GPU가 바로 실행하겠지."**

아니다. `finish()`는 단지 "이 인코더에 더 이상 명령을 추가할 수 없다, 불변 버퍼로 만들어라"는 의미다. GPU는 `device.queue.submit()` 호출 후, 그것도 큐의 앞 작업이 끝난 다음에야 실행한다.

**오해 2: "그리는 작업마다 queue.submit() 호출하면 깔끔하고 좋겠지."**

성능 안티패턴이다. `submit()` 한 번은 드라이버 syscall과 동기화 비용을 동반한다. 1000번 호출하면 1000번의 syscall이다. 프레임당 1~2번의 submit이 보통이다.

**오해 3: "커맨드 버퍼를 재사용하면 빠르겠지."**

WebGPU의 `GPUCommandBuffer`는 한 번 제출하면 끝이다. **재사용 불가능**하다. 매 프레임 새로 인코딩해야 한다. 이는 명시적 동기화 모델을 단순하게 유지하려는 의도적 설계다. Vulkan은 재사용 가능한 secondary command buffer를 가지지만, WebGPU는 웹 보안 모델 때문에 단순화했다.

**오해 4: "renderPass.end()와 encoder.finish()는 같은 거 아닌가?"**

다르다. `renderPass.end()`는 "이 렌더 패스 종료, 다음 패스 시작 가능"이고, `encoder.finish()`는 "이 커맨드 버퍼 전체 종료"다. 한 인코더 안에 여러 렌더 패스와 컴퓨트 패스를 섞을 수 있다.

## ✨ 올바른 이해와 사용

기본 패턴:

```javascript
function renderFrame() {
    // [1] 인코더 생성 (가벼움)
    const encoder = device.createCommandEncoder({ label: 'frame-encoder' });

    // [2] 렌더 패스 1: G-buffer 생성
    {
        const pass = encoder.beginRenderPass({
            colorAttachments: [
                { view: gBufferAlbedo, loadOp: 'clear', storeOp: 'store', clearValue: [0,0,0,0] },
                { view: gBufferNormal, loadOp: 'clear', storeOp: 'store', clearValue: [0,0,0,0] },
            ],
            depthStencilAttachment: { view: depthView, depthLoadOp: 'clear', depthStoreOp: 'store', depthClearValue: 1.0 },
        });
        pass.setPipeline(gBufferPipeline);
        for (const obj of opaqueObjects) {
            pass.setBindGroup(0, obj.bindGroup);
            pass.setVertexBuffer(0, obj.vbo);
            pass.draw(obj.vertexCount);
        }
        pass.end();
    }

    // [3] 컴퓨트 패스: 라이팅 계산
    {
        const pass = encoder.beginComputePass();
        pass.setPipeline(lightingPipeline);
        pass.setBindGroup(0, lightingBindGroup);
        pass.dispatchWorkgroups(Math.ceil(width / 8), Math.ceil(height / 8));
        pass.end();
    }

    // [4] 렌더 패스 2: 최종 화면에 합성
    {
        const pass = encoder.beginRenderPass({
            colorAttachments: [{
                view: context.getCurrentTexture().createView(),
                loadOp: 'clear', storeOp: 'store',
                clearValue: { r: 0, g: 0, b: 0, a: 1 },
            }],
        });
        pass.setPipeline(compositePipeline);
        pass.setBindGroup(0, compositeBindGroup);
        pass.draw(3); // 전체 화면 삼각형
        pass.end();
    }

    // [5] 인코더 마감 → 버퍼화
    const cmdBuffer = encoder.finish();

    // [6] 한 번에 제출
    device.queue.submit([cmdBuffer]);
}
```

세 개의 패스가 모두 한 커맨드 버퍼에 들어가서 한 번의 `submit()`으로 제출된다. 패스 사이의 동기화(barrier)는 WebGPU 런타임이 자동으로 삽입한다.

명령 흐름을 시각화하면:

```
                  CPU (Frame N)
  ┌───────────────────────────────────────────────────┐
  │  createCommandEncoder()                            │
  │    beginRenderPass() ─┐                            │
  │      setPipeline()    │ Pass 1: G-Buffer           │
  │      setBindGroup()   │  (opaque objects)          │
  │      draw() × N       │                            │
  │    end()              ┘                            │
  │    beginComputePass()─┐                            │
  │      dispatch()       │ Pass 2: Lighting           │
  │    end()              ┘                            │
  │    beginRenderPass() ─┐                            │
  │      draw()           │ Pass 3: Composite          │
  │    end()              ┘                            │
  │  finish()  →  CommandBuffer                        │
  │  queue.submit([cmdBuffer])                         │
  └─────────────────────┬─────────────────────────────┘
                        │ (한 번의 syscall)
                        ▼
              ┌──────────────────┐
              │   GPU 명령 큐     │
              │ ┌──────┬──────┐  │
              │ │Frame │Frame │  │
              │ │ N-1  │  N   │  │
              │ └──────┴──────┘  │
              └────────┬─────────┘
                       │
                       ▼
                  GPU 실행 (병렬)
```

CPU는 프레임 N을 인코딩하는 동안 GPU는 프레임 N-1을 실행한다. 이게 **CPU-GPU 파이프라이닝**이다.

## 🔬 내부 동작 원리

`encoder.draw()`를 호출하면 무슨 일이 일어나는가? 자바스크립트 측에서는:

1. 인자 검증(현재 파이프라인이 설정되어 있는가, 정점 수가 범위 내인가).
2. 인코더 내부 버퍼에 명령 직렬화. 단순한 바이트 시퀀스다.

이 단계에서는 **GPU와 통신하지 않는다**. CPU 측 메모리에 명령어를 쌓을 뿐이다. 그래서 매우 싸다.

`encoder.finish()` 시점:
1. 인코더 내부 명령 시퀀스를 검증(상태 일관성, 자원 동기화 요구사항).
2. 백엔드별 네이티브 명령 버퍼(`MTLCommandBuffer`, `VkCommandBuffer`, `ID3D12CommandList`)로 변환.
3. 자동 barrier/transition 삽입(예: 텍스처가 렌더 타겟이었다가 다음 패스에서 sampled texture로 쓰이면 layout transition 필요).

`queue.submit()` 시점:
1. 커맨드 버퍼 배열을 백엔드 큐에 한 번의 syscall로 제출.
2. GPU 스케줄러가 큐에서 작업을 꺼내 실행. CPU는 즉시 반환.

이 모델 덕분에 CPU는 GPU의 실행을 기다리지 않는다. 일반적으로 GPU는 1~2 프레임 뒤처져 실행되고, 이를 통해 CPU 인코딩 비용과 GPU 실행 비용이 병렬로 흘러간다.

**멀티스레드 인코딩**: 별도 워커에서 인코더를 만들어 명령을 쌓고, 메인 스레드는 finish 결과만 받아 submit하면 된다.

```javascript
// main.js
const worker = new Worker('encode-worker.js', { type: 'module' });
worker.postMessage({ device, sceneData }, [/* transferables */]);
worker.onmessage = (e) => {
    const cmdBuffer = e.data.cmdBuffer; // GPUCommandBuffer는 transferable
    device.queue.submit([cmdBuffer]);
};

// encode-worker.js (의사 코드)
self.onmessage = (e) => {
    const encoder = device.createCommandEncoder();
    // ... 무거운 인코딩 작업 ...
    const cmdBuffer = encoder.finish();
    self.postMessage({ cmdBuffer }, [cmdBuffer]);
};
```

(주: 2026년 현재 `GPUCommandBuffer`의 worker 간 transfer는 표준 진행 중인 기능이다. 환경에 따라 지원이 다를 수 있다.)

## 💻 실험으로 확인하기

```javascript
// 실험 1: submit 빈도가 미치는 영향
async function benchmark(submitFreq) {
    const t0 = performance.now();
    for (let frame = 0; frame < 60; frame++) {
        const buffers = [];
        for (let i = 0; i < 100; i++) {
            const encoder = device.createCommandEncoder();
            const pass = encoder.beginRenderPass(passDesc);
            pass.setPipeline(pipeline);
            pass.setBindGroup(0, bindGroup);
            pass.draw(3);
            pass.end();
            buffers.push(encoder.finish());

            if (submitFreq === 'each') {
                device.queue.submit([buffers.pop()]);
            }
        }
        if (submitFreq === 'batch') {
            device.queue.submit(buffers);
        }
        await device.queue.onSubmittedWorkDone();
    }
    return performance.now() - t0;
}

// 케이스 A: 100번 submit (매번)
console.log('각각 submit:', await benchmark('each'));
// 케이스 B: 1번 submit (모아서)
console.log('일괄 submit:', await benchmark('batch'));
```

전형적인 결과: A가 B보다 3~5배 느리다. syscall과 큐 동기화 비용이 누적되기 때문이다.

```javascript
// 실험 2: 멀티스레드 인코딩 효과
// 메인 스레드 단독 vs 워커 4개 병렬
// 같은 양의 인코딩을 워커로 분산하면 메인 스레드 블록 시간이 크게 감소
```

DevTools의 Performance 탭에서 "GPU" 트랙을 보면 커맨드 버퍼 제출 타이밍과 GPU 실행 타이밍을 볼 수 있다.

## ⚡ 성능 임팩트

`queue.submit()` 호출 1회의 비용은 데스크톱에서 약 100~300 마이크로초다. 이게 적어 보이지만:
- 60fps라면 프레임당 1번 submit = 0.3ms (괜찮음).
- 프레임당 100번 submit = 30ms (예산 초과).

게임 엔진이나 복잡한 UI 합성에서 보통 프레임당 submit 횟수는:
- **매우 잘 설계됨**: 1회 (모든 패스를 하나의 커맨드 버퍼에).
- **일반적**: 2~4회 (CPU 측 작업 분할, async copy 등).
- **문제 있음**: 10회 이상.

멀티스레드 인코딩의 효과:
- 인코딩 작업이 CPU 1코어에서 8ms 걸린다면, 4코어 분산 시 약 2~3ms로 줄어든다.
- 메인 스레드의 input/JS 작업과 인코딩이 병렬화되어 입력 지연도 줄어든다.

## 🤔 트레이드오프

이 모델의 장점:
- 한 번의 syscall로 많은 작업 처리 → 낮은 CPU 오버헤드.
- 명시적 비동기 모델 → CPU-GPU 파이프라이닝이 자연스러움.
- 멀티스레드 인코딩 가능.
- 자동 barrier로 사용자가 동기화 신경 안 써도 됨.

단점:
- API 사용자가 "지금 GPU가 어디까지 했는가"를 직접 추적해야 할 때가 있음(`mapAsync`).
- 커맨드 버퍼 재사용 불가 → 매 프레임 새 인코딩.
- 자동 barrier는 편하지만 가끔 비효율적인 transition을 만듦(Vulkan보다 미세 제어가 적음).
- 디버깅이 어려움. 명령이 제출 후에 비동기로 실행되므로 에러 위치 추적이 힘듦.

## 📌 핵심 정리

- WebGPU의 명령은 **인코더 → 커맨드 버퍼 → 큐 제출** 3단계로 흐른다.
- `encoder.finish()`는 GPU 실행이 아니라 "버퍼 봉인"이다. `queue.submit()`이 실제 GPU 큐 제출이다.
- **submit 횟수를 최소화**해야 한다. 프레임당 1~2회가 이상적.
- 커맨드 버퍼는 일회용. 매 프레임 새로 인코딩.
- 인코더는 독립 객체라 **워커 스레드에서 병렬로 만들 수 있다**(멀티스레드 인코딩).
- CPU는 프레임 N을 인코딩하는 동안 GPU는 프레임 N-1을 실행하는 **CPU-GPU 파이프라이닝**이 자연스럽게 일어난다.

## 🤔 생각해볼 문제

1. `queue.submit([buffer1, buffer2])`와 `queue.submit([buffer1]); queue.submit([buffer2])`는 어떻게 다른가? GPU 실행 순서는 같은가, 성능 차이는?
2. 한 인코더에 너무 많은 명령을 쌓으면 어떤 문제가 생길까? 메모리 외에 GPU 측 한계는?
3. 모바일 환경에서 멀티스레드 인코딩의 효과가 더 큰가 작은가? 빅-리틀 코어 구조와 연결지어 생각해보라.
4. `mapAsync`로 GPU 결과를 CPU에서 읽으려 할 때, 어떻게 "이 결과가 사용 가능"한지 판단하는가? 큐 모델과 연결지어 설명하라.
5. SwiftUI/Compose가 매 프레임 트리를 재구성한다는 점을 고려하면, 그 위의 GPU 백엔드는 커맨드 버퍼를 어떻게 관리해야 할까? UI 변경의 지역성(locality)을 활용할 수 있는가?

---

<div align="center">

[← 이전: WebGPU 명시적 파이프라인](./02-webgpu-explicit-pipeline.md) | [🏠 홈](../README.md) | [다음: 컴퓨트 셰이더 →](./04-compute-shader-gpgpu.md)

</div>
