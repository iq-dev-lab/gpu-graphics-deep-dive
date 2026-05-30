# Chapter 5.5. 네이티브 대조 — Metal / Vulkan과의 관계

> **🎯 핵심 질문**: WebGPU를 배우면 결국 iOS의 Metal과 안드로이드의 Vulkan을 동시에 이해하게 되는가? 그리고 UI 프레임워크는 어디서 이들과 만나는가?

## 🔍 왜 이게 존재하는가

WebGPU는 단독으로 발명된 API가 아니다. 세 개의 모던 명시적 그래픽스 API를 공통분모로 묶은 결과물이다:

- **Vulkan** (Khronos, 2016): 크로스 플랫폼. 안드로이드, 리눅스, 윈도우, macOS(MoltenVK 경유). 가장 명시적이고 가장 장황함.
- **Metal** (Apple, 2014): iOS, macOS, tvOS, visionOS. Apple 생태계 전용. 상대적으로 단순함.
- **Direct3D 12** (Microsoft, 2015): Windows, Xbox. PC 게임의 주류.

이 세 API는 설계 시기와 철학이 거의 같다. 셰이더와 상태를 미리 굳혀서 파이프라인 객체로 만들고, 커맨드 버퍼에 명령을 쌓아 큐에 제출하고, 자원 동기화를 명시적으로 다루고, 컴퓨트 셰이더를 1급으로 지원한다. WebGPU는 이 공통 모델을 웹의 안전성 요구사항(메모리 보호, 결정적 동작)에 맞춰 다시 추상화했다.

이게 중요한 이유: **WebGPU의 멘탈 모델을 익히면 Metal/Vulkan/D3D12 학습 비용이 크게 줄어든다.** 그리고 모바일 UI 프레임워크(SwiftUI, Jetpack Compose)의 GPU 백엔드를 이해하는 데 직접 도움이 된다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "WebGPU는 그냥 Vulkan/Metal의 얇은 래퍼겠지."**

아니다. WebGPU는 별도의 검증 레이어, 자동 동기화, 단순화된 메모리 모델을 갖는다. 예를 들어 Vulkan의 `VkImageLayout` 전환은 사용자가 명시해야 하지만, WebGPU는 자동이다. 대신 미세 제어를 일부 잃는다.

**오해 2: "Apple 기기는 Metal만 쓰니까 Vulkan은 의미 없다."**

iOS는 공식적으로 Vulkan을 지원하지 않지만, MoltenVK라는 Vulkan→Metal 변환 레이어가 있어서 크로스 플랫폼 엔진(Unity, Unreal, BGFX)이 활용한다. 그리고 WebGPU의 백엔드 구현(Safari)은 Metal 위에 올라간다.

**오해 3: "Android는 Vulkan만 쓴다."**

실제로는 OpenGL ES와 Vulkan이 공존한다. 안드로이드 12+ 이상에서 RenderThread가 Vulkan 백엔드를 쓸 수 있게 되었지만, 디바이스 호환성 때문에 GL ES도 여전히 살아있다.

**오해 4: "UI 프레임워크는 GPU API와 무관하다."**

크게 무관하다고 생각하기 쉽지만, SwiftUI의 합성기는 Metal로 그리고, Compose의 Skia 백엔드는 GL ES/Vulkan을 쓴다. 어떤 백엔드냐에 따라 성능 특성과 지원 효과(예: 블러, 그림자)가 달라진다.

## ✨ 올바른 이해와 사용

WebGPU 개념의 네이티브 매핑:

| WebGPU | Vulkan | Metal | D3D12 |
|---|---|---|---|
| `GPUDevice` | `VkDevice` | `MTLDevice` | `ID3D12Device` |
| `GPUAdapter` | `VkPhysicalDevice` | (없음, device가 직접 표상) | `IDXGIAdapter` |
| `GPUQueue` | `VkQueue` | `MTLCommandQueue` | `ID3D12CommandQueue` |
| `GPUBuffer` | `VkBuffer` + `VkDeviceMemory` | `MTLBuffer` | `ID3D12Resource` (buffer) |
| `GPUTexture` | `VkImage` + `VkDeviceMemory` | `MTLTexture` | `ID3D12Resource` (texture) |
| `GPUTextureView` | `VkImageView` | `MTLTexture`의 view | descriptor |
| `GPUSampler` | `VkSampler` | `MTLSamplerState` | sampler descriptor |
| `GPUShaderModule` | `VkShaderModule` (SPIR-V) | `MTLLibrary`/`MTLFunction` | `ID3DBlob` (DXIL) |
| `GPURenderPipeline` | `VkPipeline` (graphics) | `MTLRenderPipelineState` | `ID3D12PipelineState` |
| `GPUComputePipeline` | `VkPipeline` (compute) | `MTLComputePipelineState` | `ID3D12PipelineState` |
| `GPUBindGroupLayout` | `VkDescriptorSetLayout` | argument buffer 구조 | root signature parts |
| `GPUBindGroup` | `VkDescriptorSet` | `MTLArgumentEncoder` 결과 | descriptor heap entry |
| `GPUCommandEncoder` | `VkCommandBuffer` (begin) | `MTLCommandBuffer` (encoder 생성) | `ID3D12GraphicsCommandList` |
| `GPUCommandBuffer` | `VkCommandBuffer` (end) | `MTLCommandBuffer` (committed) | `ID3D12CommandList` |
| `GPURenderPassEncoder` | `VkRenderPass` + cmd | `MTLRenderCommandEncoder` | rendering scope |
| `GPUComputePassEncoder` | (없음, 같은 cmd buffer) | `MTLComputeCommandEncoder` | (같은 list) |
| `dispatchWorkgroups()` | `vkCmdDispatch` | `dispatchThreadgroups` | `Dispatch` |
| `draw()` | `vkCmdDraw` | `drawPrimitives` | `DrawInstanced` |
| `queue.submit()` | `vkQueueSubmit` | `commandBuffer.commit()` | `ExecuteCommandLists` |
| WGSL | SPIR-V (via 변환) | MSL | HLSL → DXIL |
| 자동 barrier | `VkPipelineBarrier` (수동) | `MTLResourceBarrier` (자동/수동 혼합) | `ResourceBarrier` (수동) |

이 표가 의미하는 것: WebGPU의 모든 개념이 거의 1:1로 네이티브 API에 매핑된다. 차이는 두 가지다.
- **자동 vs 수동 동기화**: WebGPU는 자동, Vulkan/D3D12는 수동(Metal은 중간).
- **검증 강도**: WebGPU는 모든 호출 검증, 네이티브는 검증 레이어가 별도(release 빌드에서 빠짐).

### 모바일 UI 프레임워크와의 연결

```
iOS                              Android
┌───────────────────────────┐   ┌───────────────────────────┐
│   SwiftUI / UIKit         │   │   Compose / View System    │
└───────────────┬───────────┘   └───────────────┬───────────┘
                ↓                                ↓
┌───────────────────────────┐   ┌───────────────────────────┐
│   Core Animation          │   │   RenderNode / RenderThread│
│   (CALayer 트리)          │   │   (HWUI / Skia)            │
└───────────────┬───────────┘   └───────────────┬───────────┘
                ↓                                ↓
┌───────────────────────────┐   ┌───────────────────────────┐
│   Metal                   │   │   Vulkan (모던) / GL ES    │
│   (Apple GPU)             │   │   (Mali / Adreno / Tegra)  │
└───────────────────────────┘   └───────────────────────────┘
```

iOS:
- SwiftUI/UIKit이 뷰 트리를 만들면 Core Animation이 CALayer 트리로 변환.
- Core Animation의 합성기(compositor)는 Metal을 직접 사용해 각 layer를 텍스처로 그리고 합성.
- 사용자 코드의 `Metal` 호출과 같은 GPU/큐를 공유 (zero-copy 합성).

Android:
- Compose/View가 RenderNode 트리를 만들면 RenderThread가 처리.
- HWUI(전통)는 OpenGL ES, 신버전은 Skia가 Vulkan 백엔드 가능.
- Android 10+에서 GameMode 등에서 Vulkan이 적극 사용됨.

WebGPU 개념을 알면 이 백엔드들의 동작이 보인다. 예를 들어 SwiftUI의 `Image`를 화면에 그리는 것은 Metal의 `MTLRenderPipelineState`(WebGPU의 `GPURenderPipeline`에 대응)를 통해 텍스처 샘플링 셰이더가 실행되는 일이다.

## 🔬 내부 동작 원리

각 API의 동기화 모델 비교가 핵심이다.

**Vulkan (가장 명시적)**:
```cpp
// 컴퓨트 → 렌더 사이에 사용자가 직접 barrier 삽입
VkImageMemoryBarrier barrier = {
    .oldLayout = VK_IMAGE_LAYOUT_GENERAL, // compute write
    .newLayout = VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL, // sampling
    .srcAccessMask = VK_ACCESS_SHADER_WRITE_BIT,
    .dstAccessMask = VK_ACCESS_SHADER_READ_BIT,
    .image = myImage,
};
vkCmdPipelineBarrier(cmdBuf,
    VK_PIPELINE_STAGE_COMPUTE_SHADER_BIT,
    VK_PIPELINE_STAGE_FRAGMENT_SHADER_BIT,
    0, 0, nullptr, 0, nullptr, 1, &barrier);
```

**WebGPU (자동)**:
```javascript
// barrier 없음. 런타임이 자원 사용 패턴을 추적하고 자동 삽입.
const computePass = encoder.beginComputePass();
computePass.setPipeline(blurPipeline);
computePass.dispatchWorkgroups(...);
computePass.end();
// 다음 패스에서 같은 텍스처를 sampling하면 런타임이 알아서 처리
const renderPass = encoder.beginRenderPass({...});
renderPass.setBindGroup(0, bgWithBlurredTex);
renderPass.draw(...);
renderPass.end();
```

이 자동화의 대가: WebGPU는 보수적인 barrier를 넣는다(필요한 것보다 강한 동기화). Vulkan은 사용자가 정확한 stage/access를 알면 더 효율적인 barrier를 짤 수 있다. 일반적으로 5~15% 성능 차이.

**Metal (중간)**: 자동 hazard tracking이 기본 켜져 있어서 WebGPU와 비슷하다. 끄고 수동 관리도 가능.

### 셰이더 언어 변환

WGSL은 백엔드별로 변환된다:
- macOS/iOS Safari: WGSL → MSL (Tint 컴파일러 경유).
- Windows Chrome: WGSL → HLSL → DXIL.
- Linux/Android Chrome: WGSL → SPIR-V.

이 변환은 파이프라인 생성 시 1회 실행되고 캐시된다. 결과 머신 코드는 드라이버가 또 한번 컴파일한다.

## 💻 실험으로 확인하기

같은 WebGPU 코드가 플랫폼별로 어떻게 실행되는지 확인:

```javascript
const adapter = await navigator.gpu.requestAdapter();
console.log('백엔드 정보:', await adapter.requestAdapterInfo());
// macOS Chrome 출력 예: { vendor: 'apple', architecture: 'common-3', device: 'Apple M1', description: 'Metal' }
// Windows Chrome: { ..., description: 'Vulkan' } 또는 'D3D12'
// Android Chrome: { ..., description: 'Vulkan' }
```

같은 셰이더를 작성하고 다른 OS에서 실행하면, WGSL → 각 백엔드 IR 변환이 어떻게 다른지 `--enable-dawn-features` 플래그로 디버깅 출력을 볼 수 있다.

또는 직접 비교: iOS Safari에서 WebGPU 앱과 Xcode에서 Metal 코드 작성을 동시에 해보면 멘탈 모델이 거의 같다는 걸 체감할 수 있다.

## ⚡ 성능 임팩트

같은 작업의 플랫폼별 상대 성능 (M1 Mac 기준, 동등 GPU):

| 작업 | 네이티브 (Metal/Vulkan) | WebGPU | 오버헤드 |
|---|---|---|---|
| 단순 드로우콜 | 1 μs | 2–3 μs | 2–3배 |
| 복잡한 씬 (1000 드로우콜) | 3 ms | 4–6 ms | 1.3–2배 |
| 컴퓨트 디스패치 | 1 μs | 1–2 μs | 1.5배 |
| 셰이더 컴파일 | 5 ms | 8–15 ms | 2–3배 (WGSL → MSL 변환) |

WebGPU의 오버헤드 원인:
- 검증 레이어가 항상 켜져 있음(웹 보안).
- 자동 barrier가 보수적.
- WGSL→네이티브 IR 변환.

대부분의 앱에서는 네이티브 대비 1.5~2배의 오버헤드를 감수하고 크로스 플랫폼 이식성을 얻는 게 합리적이다. 모바일에서도 네이티브 Metal/Vulkan과 WebGPU 차이는 줄어들고 있다.

### UI 프레임워크 성능과의 관련

SwiftUI/Compose가 부드러운 60fps/120fps를 유지하려면 합성기가 효율적인 GPU 백엔드를 써야 한다.
- iOS의 Core Animation은 Metal 사용 — 매우 최적화됨. SwiftUI 자체가 가벼우면 GPU 합성은 거의 공짜.
- Android의 RenderThread는 Vulkan 사용 시 OpenGL ES 대비 드로우콜 비용 1/5 수준.
- Compose Multiplatform Web 백엔드는 Skia → WebGL/WebGPU로 갈 가능성이 있고, WebGPU 사용 시 합성 비용이 크게 줄어든다.

## 🤔 트레이드오프

WebGPU vs 네이티브 직접 사용:

WebGPU 장점:
- 한 번 작성, 모든 플랫폼에서 동작(웹뿐 아니라 wgpu-native로 데스크톱/모바일도).
- 자동 동기화로 버그 줄어듦.
- 셰이더가 WGSL 하나로 통일.
- 검증 레이어가 항상 켜져 있어 안전.

네이티브 장점:
- 최대 성능(특히 동기화 미세 제어).
- 플랫폼 특화 기능(ray tracing, mesh shader 등 일부는 WebGPU에 없음).
- 디버깅 도구 풍부(Xcode GPU, RenderDoc, Nsight).
- 셰이더 컴파일 캐시 활용 쉬움.

언제 어떻게 선택해야 하는가:
- **웹 앱**: WebGPU만 가능.
- **크로스 플랫폼 도구**: WebGPU/wgpu 강력한 선택지.
- **AAA 게임/전문 그래픽스**: 네이티브.
- **UI 프레임워크 내부**: 플랫폼 네이티브를 직접 사용(SwiftUI는 Metal, Compose는 Vulkan/GL ES).

## 📌 핵심 정리

- WebGPU는 Vulkan/Metal/D3D12의 공통 모델을 웹에 추상화한 API다.
- **모든 핵심 개념이 1:1로 네이티브 API에 매핑**된다. WebGPU 학습은 네이티브 GPU API 학습의 발판이 된다.
- 가장 큰 차이는 동기화: WebGPU 자동, Vulkan/D3D12 수동, Metal 중간.
- iOS의 SwiftUI/Core Animation은 Metal 위에서 동작.
- 안드로이드의 Compose/RenderThread는 Vulkan(또는 GL ES) 위에서 동작.
- WebGPU의 네이티브 오버헤드는 1.5~3배 수준. 크로스 플랫폼성과의 트레이드오프.
- UI 프레임워크의 성능 특성은 그 아래 GPU 백엔드의 특성을 따른다. 백엔드를 알면 UI 끊김의 원인을 GPU 관점에서 진단할 수 있다.

## 🤔 생각해볼 문제

1. WebGPU의 자동 barrier 정책은 "보수적"이다. 정확히 어떤 시나리오에서 Vulkan을 직접 쓰면 더 빠른가? 그 차이를 측정하는 방법은?
2. SwiftUI의 `.shadow()` modifier가 만든 블러 그림자를 GPU 관점에서 추적하면, Metal에서 어떤 컴퓨트/렌더 패스가 일어날까? WebGPU로 같은 효과를 구현한다면?
3. Compose의 `Modifier.graphicsLayer { renderEffect = BlurEffect(...) }` 는 Android의 RenderThread에서 어떻게 처리되는가? Vulkan 백엔드 시 어떤 차이가 있는가?
4. WebGPU 앱을 wgpu-native(Rust)로 데스크톱에 포팅한다면, 어떤 부분에 추가 작업이 필요한가? 웹의 보안 모델이 적용되지 않을 때 변하는 것은?
5. iOS Safari의 WebGPU 구현이 Metal 위에 올라간다는 사실은, 사용자 코드의 WebGPU 호출이 Core Animation의 Metal 렌더링과 GPU 큐를 공유한다는 의미다. 이게 어떤 시너지 또는 충돌을 만들까?

---

<div align="center">

[← 이전: 컴퓨트 셰이더](./04-compute-shader-gpgpu.md) | [🏠 홈](../README.md) | [다음: 프레임 예산 60fps =16.6ms →](../rendering-performance/01-frame-budget.md)

</div>
