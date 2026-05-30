<div align="center">

# 🎨 GPU & Graphics Pipeline Deep Dive

**"정점(vertex) 하나가 어떻게 화면의 픽셀이 되는가"**

<br/>

> *"프레임워크로 화면을 그리는 것과, GPU가 픽셀을 어떻게 만드는지 알고 설계하는 것은 다르다"*

GPU 아키텍처(SIMT·워프·분기 발산)부터 정점→래스터→프래그먼트 파이프라인, 셰이더, WebGPU,
프레임 예산 16.6ms가 깨지는 지점까지 — **왜 끊기는가** 라는 질문으로 그래픽스의 바닥을 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![WebGPU](https://img.shields.io/badge/WebGPU-Latest-005A9C?style=flat-square&logo=webgpu&logoColor=white)](https://www.w3.org/TR/webgpu/)
[![WebGL](https://img.shields.io/badge/WebGL-2.0-990000?style=flat-square&logo=webgl&logoColor=white)](https://www.khronos.org/webgl/)
[![GLSL](https://img.shields.io/badge/GLSL%20%2F%20WGSL-Shaders-5586A4?style=flat-square)](https://thebookofshaders.com/)
[![Docs](https://img.shields.io/badge/Docs-38개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

WebGL/WebGPU 튜토리얼은 넘쳐납니다. 하지만 대부분은 **"삼각형 하나 그리기"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "GPU가 빨라서 병렬 처리됩니다" | 수천 코어 SIMT, 워프(32스레드)가 같은 명령을 동시에 실행하는 구조, CPU SIMD와의 차이 |
| "`if`문은 GPU에서 느립니다" | 워프 내 분기 발산(divergence) 시 양쪽 경로를 모두 직렬 실행하는 내부 원리 |
| "렌더링은 정점 → 픽셀로 진행됩니다" | Vertex → Primitive Assembly → Rasterize → Fragment → Output Merger 각 단계의 입출력과 병목 |
| "셰이더는 GPU에서 도는 작은 프로그램입니다" | GLSL/WGSL이 컴파일되는 경로, uniform/attribute/varying의 메모리 위치, 픽셀당 호출 비용 |
| "`드로우콜을 줄이세요`" | 드로우콜이 비싼 진짜 이유(상태 전환·동기화), 배칭/인스턴싱으로 CPU-bound를 떼어내는 방법 |
| "GPU 가속이 켜져 있습니다" | Browser Composite, Skia/Impeller, Core Animation이 어떻게 같은 GPU 파이프라인 위에서 도는지 |
| 이론 나열 | WebGPU 데모 + Spector.js 캡처 + chrome://tracing 타임라인으로 *눈으로* 증명 |

> **선행 학습 권장**: [Computer Architecture Deep Dive](https://github.com/dev-book-lab/computer-architecture-deep-dive) — 메모리 대역폭·SIMD·캐시 계층을 먼저 이해하면 GPU가 왜 그런 모양으로 진화했는지 보입니다.
>
> **🧬 수렴 지점**: 이 레포는 [Rendering Pipelines Compared](https://github.com/dev-book-lab/rendering-pipelines-compared)의 **공통 언어**입니다 — Browser·Compose·SwiftUI·Flutter가 결국 같은 GPU 파이프라인을 어떻게 다르게 포장하는지 비교하기 위한 토대.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![GPU Arch](https://img.shields.io/badge/🔹_Ch1-GPU가_존재하는_이유-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](./gpu-architecture/01-why-gpu-exists.md)
[![Pipeline](https://img.shields.io/badge/🔹_Ch2-파이프라인_전체_조망-005A9C?style=for-the-badge&logo=webgpu&logoColor=white)](./graphics-pipeline/01-pipeline-overview.md)
[![Shaders](https://img.shields.io/badge/🔹_Ch3-셰이더_언어_GLSL_WGSL-5586A4?style=for-the-badge)](./shader-programming/01-shader-language-basics.md)
[![Buffers](https://img.shields.io/badge/🔹_Ch4-정점_인덱스_버퍼-FF6B35?style=for-the-badge)](./buffers-textures-resources/01-vertex-index-buffer.md)
[![WebGPU](https://img.shields.io/badge/🔹_Ch5-WebGL_상태_머신_모델-990000?style=for-the-badge&logo=webgl&logoColor=white)](./webgl-to-webgpu/01-webgl-state-machine.md)
[![Perf](https://img.shields.io/badge/🔹_Ch6-프레임_예산_16.6ms-DC143C?style=for-the-badge)](./rendering-performance/01-frame-budget.md)
[![UI Conv](https://img.shields.io/badge/🔹_Ch7-2D도_결국_GPU다-181717?style=for-the-badge)](./ui-frameworks-and-gpu/01-2d-is-also-gpu.md)

> 🧪 **데모 디렉토리**: [`./demos/`](./demos/) — 빌드 도구 없이 브라우저에서 바로 열리는 WebGPU/WebGL HTML 예제 모음

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: GPU 아키텍처 — CPU와 무엇이 다른가

> **핵심 질문:** 왜 GPU는 CPU 코어를 늘리는 방향이 아니라, 수천 개의 작은 코어로 진화했는가?

<details>
<summary><b>SIMT·분기 발산·메모리 대역폭·PCIe 경계까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. GPU가 존재하는 이유](./gpu-architecture/01-why-gpu-exists.md) | "픽셀 200만 개에 같은 연산"이라는 워크로드 특성, 처리량(throughput) vs 지연시간(latency)의 근본적 분업, CPU가 이 일을 못 하는 이유 |
| [02. SIMT 실행 모델 — 워프와 웨이브프런트](./gpu-architecture/02-simt-warp-wavefront.md) | NVIDIA 워프(32스레드) / AMD 웨이브프런트(64스레드) 단위, 수천 스레드가 같은 명령 포인터를 공유하는 구조, CPU SIMD와의 결정적 차이 |
| [03. 분기 발산(Divergence) — `if`가 비싼 진짜 이유](./gpu-architecture/03-branch-divergence.md) | 워프 내 스레드가 다른 분기를 타면 양쪽 경로를 모두 직렬 실행, 실행 마스크(execution mask) 동작, 셰이더에서 분기를 줄이는 패턴 |
| [04. 메모리 계층과 대역폭 지배](./gpu-architecture/04-memory-hierarchy-bandwidth.md) | VRAM·L2·공유 메모리·레지스터 계층, GPU가 memory-bound가 되기 쉬운 이유, coalesced access와 대역폭 활용률 측정 |
| [05. CPU↔GPU 경계 — PCIe·커맨드 버퍼·동기화](./gpu-architecture/05-cpu-gpu-boundary.md) | PCIe 전송 비용과 정렬, 커맨드 버퍼 제출 모델, fence/semaphore 동기화가 만드는 지연, 통합 메모리(UMA) 아키텍처와의 비교 |

</details>

<br/>

### 🔹 Chapter 2: 그래픽스 파이프라인 완전 분해

> **핵심 질문:** 정점 데이터가 입력되어 프레임버퍼에 픽셀로 기록될 때까지, GPU 안에서 정확히 무슨 일이 일어나는가?

<details>
<summary><b>Vertex Shader부터 Output Merger까지 6단계 완전 분해 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 파이프라인 전체 조망](./graphics-pipeline/01-pipeline-overview.md) | 정점 입력→정점 셰이더→프리미티브 조립→래스터화→프래그먼트 셰이더→출력 병합의 데이터 흐름, 고정 단계 vs 프로그래머블 단계, 각 단계의 병렬도 |
| [02. 정점 셰이더 — 좌표 변환](./graphics-pipeline/02-vertex-shader.md) | 모델→뷰→투영(MVP) 변환, 동차좌표(homogeneous coordinates)의 의미, 클립 공간과 원근 분할, 정점당 병렬 실행 |
| [03. 프리미티브 조립과 클리핑](./graphics-pipeline/03-primitive-assembly-clipping.md) | 삼각형/선/점 프리미티브 구성, 화면 밖 잘라내기(Sutherland–Hodgman), 후면 제거(back-face culling)와 winding order |
| [04. 래스터화 — 삼각형이 픽셀이 되는 순간](./graphics-pipeline/04-rasterization.md) | 삼각형 → 프래그먼트 변환 알고리즘, 무게중심 좌표(barycentric coordinates)로 정점 속성 보간, 누가 어떤 픽셀을 덮는가의 판정 |
| [05. 프래그먼트 셰이더 — 픽셀당 색 결정](./graphics-pipeline/05-fragment-shader.md) | 픽셀 수만큼 병렬 실행되는 가장 무거운 단계, 텍스처 샘플링 비용, derivative(`dFdx`/`dFdy`)가 quad 단위로 도는 이유 |
| [06. 출력 병합 — 깊이·블렌딩·스텐실](./graphics-pipeline/06-output-merger.md) | Z-buffer 깊이 테스트, early-Z vs late-Z, 알파 블렌딩 공식, 스텐실 버퍼 활용, 프레임버퍼 ROP 단계 |

</details>

<br/>

### 🔹 Chapter 3: 셰이더 프로그래밍

> **핵심 질문:** GLSL/WGSL은 어떻게 GPU 위에서 병렬 실행되며, 한 줄의 코드가 픽셀당 비용으로 환산되면 얼마인가?

<details>
<summary><b>셰이더 언어 기초부터 라이팅·디버깅까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 셰이더 언어 — GLSL / WGSL 기본](./shader-programming/01-shader-language-basics.md) | 셰이더가 GPU 드라이버에서 컴파일되는 경로, uniform/attribute/varying(또는 WGSL의 `@group`/`@binding`)의 메모리 위치, 진입점과 스테이지 |
| [02. 좌표계와 변환 — MVP·NDC·뷰포트](./shader-programming/02-coordinate-systems-mvp.md) | 모델/월드/뷰/클립/NDC/스크린 6개 좌표계 순서, 행렬 곱이 변환을 합성하는 원리, 뷰포트 변환과 깊이 범위 |
| [03. 텍스처 샘플링 — UV·필터링·mipmap](./shader-programming/03-texture-sampling.md) | UV 좌표 보간, bilinear/trilinear/anisotropic 필터링 비용, mipmap LOD 선택 공식, 텍스처가 대역폭을 먹는 이유 |
| [04. 라이팅 기초 — Diffuse·Specular](./shader-programming/04-lighting-basics.md) | Lambert 디퓨즈와 Blinn-Phong 스페큘러의 수식, 정점 라이팅 vs 프래그먼트 라이팅, "픽셀마다 도는 코드"의 비용 감각 |
| [05. 셰이더 디버깅 — 값 시각화와 캡처](./shader-programming/05-shader-debugging.md) | `gl_FragColor`로 중간값을 색으로 출력하는 시각화 기법, Spector.js로 드로우콜·셰이더·상태 캡처, 단계별 출력 비교 |

</details>

<br/>

### 🔹 Chapter 4: 버퍼·텍스처·리소스 관리

> **핵심 질문:** CPU 메모리의 데이터가 어떻게 GPU에 올라가고, 어떤 레이아웃이 대역폭을 최대로 끌어내는가?

<details>
<summary><b>정점/인덱스 버퍼부터 프레임버퍼·오프스크린 렌더링까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 정점 / 인덱스 버퍼](./buffers-textures-resources/01-vertex-index-buffer.md) | VBO/IBO에 정점 속성을 업로드하는 방식, 인덱스 버퍼로 정점 재사용, interleaved vs separate 레이아웃의 캐시 적중률 차이 |
| [02. 유니폼 / 스토리지 버퍼 — UBO·SSBO](./buffers-textures-resources/02-uniform-storage-buffer.md) | UBO와 SSBO의 크기 한계와 정렬 규칙(std140/std430), CPU→GPU 데이터 전달 빈도와 비용, 동적 업데이트 패턴 |
| [03. 텍스처 메모리 — 포맷·압축·아틀라스](./buffers-textures-resources/03-texture-memory-compression.md) | RGBA8 vs BC7/ETC2/ASTC 압축 포맷, mipmap 메모리 비용(+33%), 텍스처 아틀라스로 대역폭·드로우콜 동시 절감 |
| [04. 리소스 바인딩 — Bind Group / Descriptor](./buffers-textures-resources/04-resource-binding.md) | WebGPU `bindGroup` / Vulkan descriptor set 모델, 상태 전환 비용, 바인딩 빈도를 줄이는 리소스 그룹화 전략 |
| [05. 프레임버퍼와 오프스크린 렌더링](./buffers-textures-resources/05-framebuffer-offscreen.md) | 렌더 타깃과 FBO, 오프스크린에 그린 결과를 다시 입력 텍스처로 쓰는 다중 패스, 포스트 프로세싱 파이프라인 |

</details>

<br/>

### 🔹 Chapter 5: WebGL → WebGPU

> **핵심 질문:** 왜 WebGL을 두고 WebGPU가 만들어졌고, 명시적 파이프라인 모델은 무엇을 해결하는가?

<details>
<summary><b>WebGL 상태 머신부터 컴퓨트 셰이더·네이티브 대응까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. WebGL 상태 머신 모델](./webgl-to-webgpu/01-webgl-state-machine.md) | OpenGL ES 기반 전역 상태 머신, `gl.bindBuffer`/`gl.useProgram`이 보이지 않는 컨텍스트를 바꾸는 구조, 드로우콜마다 상태 설정의 CPU 오버헤드 |
| [02. WebGPU의 등장 — 명시적 파이프라인](./webgl-to-webgpu/02-webgpu-explicit-pipeline.md) | `GPURenderPipeline`/`GPUBindGroupLayout`로 상태를 미리 굳히는 모델, Vulkan/Metal/D3D12를 웹에 추상화한 설계 의도 |
| [03. 명령 제출 모델 — 커맨드 인코더](./webgl-to-webgpu/03-command-submission-model.md) | `GPUCommandEncoder`로 커맨드 버퍼를 미리 구성→`queue.submit()`로 일괄 제출, CPU 오버헤드가 줄어드는 원리, 멀티스레드 인코딩 |
| [04. 컴퓨트 셰이더 — GPGPU](./webgl-to-webgpu/04-compute-shader-gpgpu.md) | 그래픽 외 범용 GPU 연산, 워크그룹/스레드 그룹 모델, 공유 메모리와 동기화, 이미지 처리·물리 시뮬레이션 예제 |
| [05. 네이티브 대조 — Metal / Vulkan과의 관계](./webgl-to-webgpu/05-native-backend-mapping.md) | WebGPU 개념이 Metal/Vulkan/D3D12로 매핑되는 표, iOS Core Animation·Android RenderThread가 쓰는 백엔드 위치 |

</details>

<br/>

### 🔹 Chapter 6: 렌더링 성능

> **핵심 질문:** 16.6ms 프레임 예산이 깨질 때, CPU와 GPU 중 어디서 깨졌는지 어떻게 증명하는가?

<details>
<summary><b>프레임 예산부터 드로우콜·overdraw·대역폭·프로파일링·jank 진단까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 프레임 예산 — 60fps = 16.6ms](./rendering-performance/01-frame-budget.md) | 60fps/120fps/144fps 예산 분해, CPU 시간(씬 준비·드로우콜 제출)과 GPU 시간(래스터·셰이더)을 분리해서 보는 방법 |
| [02. 드로우콜 비용 — 배칭과 인스턴싱](./rendering-performance/02-draw-call-cost.md) | 드로우콜이 비싼 진짜 이유(드라이버 검증·상태 전환), 배칭/인스턴싱(`drawElementsInstanced`)으로 CPU-bound 떼어내기, CPU vs GPU bound 판별 |
| [03. Overdraw — 같은 픽셀을 여러 번 칠하는 낭비](./rendering-performance/03-overdraw.md) | 투명도·레이어 누적으로 프래그먼트 셰이더 호출이 폭증하는 패턴, 측정 방법(overdraw 시각화), 정렬과 가림(occlusion) 최적화 |
| [04. 대역폭 병목 — 텍스처·프레임버퍼 트래픽](./rendering-performance/04-bandwidth-bottleneck.md) | 해상도가 비용에 미치는 영향(2K→4K는 4배), 모바일 타일 기반 GPU(TBDR)와 대역폭 절감, mipmap이 대역폭에 미치는 효과 |
| [05. GPU 프로파일링 — Tracing과 Timestamp Query](./rendering-performance/05-gpu-profiling.md) | chrome://tracing의 `gpu`/`cc`/`blink` 카테고리 읽는 법, WebGPU `timestamp-query`로 패스별 시간 직접 측정, 프레임 캡처 |
| [06. 끊김(Jank) 진단 — 케이스 분류](./rendering-performance/06-jank-diagnosis.md) | 프레임 드롭 원인 3분류(CPU 준비·GPU 처리·합성 단계), 셰이더 컴파일 jank, 스크롤 끊김이 GPU 관점에서 보이는 모습 |

</details>

<br/>

### 🔹 Chapter 7: UI 프레임워크와 GPU — 수렴

> **핵심 질문:** Browser·Compose·SwiftUI·Flutter는 결국 같은 GPU 파이프라인 위에서 도는데, 왜 성능 프로파일이 다르게 보이는가?

<details>
<summary><b>2D 렌더링·합성·Skia/Impeller·Core Animation·텍스트까지, 수렴 지점 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 2D도 결국 GPU다](./ui-frameworks-and-gpu/01-2d-is-also-gpu.md) | UI 사각형/텍스트/이미지가 삼각형 2개 + 텍스처 + 셰이더로 환원되는 원리, 둥근 모서리와 그림자가 셰이더 트릭으로 구현되는 방식 |
| [02. 합성(Compositing) — 레이어를 GPU에서 합치기](./ui-frameworks-and-gpu/02-compositing-layers.md) | 브라우저 Composite 단계의 실체, 레이어 승격(`will-change`/`transform: translateZ(0)`)이 GPU에 주는 영향, 합성기 vs 페인트의 분업 |
| [03. Skia / Impeller — 2D 엔진의 GPU 번역](./ui-frameworks-and-gpu/03-skia-impeller.md) | Skia의 명령 큐가 GPU 드로우콜로 변환되는 흐름, Flutter Impeller가 셰이더 컴파일 jank(`SkSL`)를 해결한 방식 |
| [04. Core Animation / RenderThread](./ui-frameworks-and-gpu/04-core-animation-renderthread.md) | iOS Render Server의 별도 프로세스 합성, Android RenderThread가 UI 스레드와 분리된 이유, 두 OS의 GPU 제출 차이 |
| [05. 텍스트 렌더링 — 글리프 아틀라스](./ui-frameworks-and-gpu/05-text-rendering-glyph-atlas.md) | 글리프를 텍스처 아틀라스에 캐싱하는 방식, 서브픽셀 렌더링과 hinting, 텍스트가 의외로 무거운 이유와 캐시 무효화 시점 |
| [06. 종합: 같은 파이프라인, 다른 포장](./ui-frameworks-and-gpu/06-same-pipeline-different-wrappers.md) | Browser·Compose·SwiftUI·Flutter를 GPU 관점에서 재해석, 각 프레임워크의 성능 함정 위치 매핑(→ [rendering-pipelines-compared](https://github.com/dev-book-lab/rendering-pipelines-compared)) |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "왜 스크롤이 끊기지?"를 GPU 관점으로 설명하고 싶은 개발자 (2주)</b></summary>

<br/>

**Week 1 — GPU가 무엇이고, 파이프라인이 어떻게 도는가**
```
Ch1-01  GPU가 존재하는 이유 (처리량 vs 지연)
Ch1-02  SIMT 실행 모델
Ch2-01  파이프라인 전체 조망
Ch2-05  프래그먼트 셰이더 (가장 무거운 단계)
```

**Week 2 — 16.6ms가 깨지는 지점을 짚어내기**
```
Ch6-01  프레임 예산 — 60fps = 16.6ms
Ch6-02  드로우콜 비용
Ch6-03  Overdraw
Ch6-06  Jank 진단 (스크롤 끊김 케이스)
```

</details>

<details>
<summary><b>🔵 GPU 파이프라인을 원리부터 끝까지 이해하고 싶은 개발자 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — GPU 아키텍처 (SIMT·분기 발산·대역폭)
Week 2  Chapter 2 전체 — 그래픽스 파이프라인 6단계 완전 분해
Week 3  Chapter 3 전체 — 셰이더 프로그래밍 (GLSL/WGSL·좌표 변환·라이팅)
Week 4  Chapter 4 전체 — 버퍼·텍스처·리소스 관리
Week 5  Chapter 5 전체 — WebGL → WebGPU (명시적 파이프라인·컴퓨트 셰이더)
Week 6  Chapter 6 전체 — 렌더링 성능 (드로우콜·overdraw·프로파일링)
Week 7  Chapter 7 전체 — UI 프레임워크와 GPU 수렴
```

</details>

<details>
<summary><b>🔴 60fps 깨지는 화면을 실제로 살리는 게 목표인 개발자 (집중 코스)</b></summary>

<br/>

```
실측 기반 최적화 경로 (프레임타임 직접 개선)

Step 1  Ch6-01  프레임 예산 분해 → CPU/GPU 시간 분리해서 보기
Step 2  Ch6-05  GPU 프로파일링 → chrome://tracing + timestamp query로 병목 단계 특정
Step 3  Ch6-02  드로우콜 비용 → 배칭/인스턴싱으로 CPU-bound 떼어내기
Step 4  Ch6-03  Overdraw → 투명 레이어 누적 진단·개선
Step 5  Ch6-04  대역폭 병목 → 텍스처 압축·mipmap·해상도 정책
Step 6  Ch7-02  합성(Compositing) → 레이어 승격 전략 재검토
Step 7  Ch7-03  Skia / Impeller → 셰이더 컴파일 jank 해소

각 문서의 "⚡ 성능 임팩트" 섹션에서 Before/After 프레임타임과 드로우콜 수를 확인하세요.
```

</details>

---

## 🔬 검증 환경

> **docker-compose 불필요.** 빌드 도구도 필요 없습니다. **최신 Chrome + Spector.js + chrome://tracing** 만으로 모든 실험이 재현됩니다.

```bash
# 1) WebGPU 지원 확인
#    chrome://gpu → "WebGPU: Hardware accelerated" 확인

# 2) 드로우콜·셰이더·상태 캡처 — Spector.js
#    브라우저 확장 설치 → 캔버스 프레임 캡처 → 단계별 상태/셰이더/텍스처 확인
#    https://spector.babylonjs.com/

# 3) CPU/GPU 타임라인 — chrome://tracing (또는 DevTools Performance)
#    record → 'gpu', 'cc'(compositor), 'blink' 카테고리에서 프레임 단계 분석

# 4) WebGPU 정밀 측정 — timestamp query
#    requiredFeatures: ['timestamp-query'] → 패스별 GPU 시간 직접 측정

# 5) Overdraw 시각화 실험
#    반투명 사각형 N겹 → 프래그먼트 셰이더 호출 폭증을 프레임타임으로 관찰

# 6) 데모 실행
#    ./demos/*.html 을 Chrome에서 직접 열기 (서버 불필요)
```

**대표 실험**: 같은 화면을 드로우콜 1000개 vs 인스턴싱 1개로 그려 CPU 시간 비교 · 반투명 레이어 겹침으로 overdraw가 프레임타임에 주는 영향 측정 · WebGL 상태 전환 vs WebGPU 커맨드 버퍼의 CPU 오버헤드 대조.

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 이 단계/개념이 파이프라인에 들어온 배경 |
| 😱 **흔한 오해 또는 잘못된 사용** | Before — "GPU 가속" 같은 추상어로 넘어가는 잘못된 멘탈 모델 |
| ✨ **올바른 이해와 사용** | After — 정점→래스터→프래그먼트 어느 단계 일인지 정확히 짚는 시각 |
| 🔬 **내부 동작 원리** | 파이프라인 단계 다이어그램 + 셰이더 코드 + 좌표 변환 시각화 |
| 💻 **실험으로 확인하기** | WebGPU/WebGL 데모 + Spector.js 캡처 스크린샷 + chrome://tracing 타임라인 |
| ⚡ **성능 임팩트** | Before/After 드로우콜 수, overdraw 픽셀 수, 프레임타임 비교 |
| 🤔 **트레이드오프** | 이 설계의 장단점, UI 프레임워크(Browser/Compose/SwiftUI/Flutter)가 어떻게 다르게 선택했는가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🔗 레포 연결

```
⬆️  선행
    computer-architecture-deep-dive  (메모리 대역폭·SIMD·캐시 → GPU 이해의 토대)

🤝  시너지
    browser-rendering-deep-dive      (Composite 단계가 GPU로 가는 길)
    jetpack-compose-internals-deep-dive  (Skia의 GPU 활용)
    swiftui-internals-deep-dive          (Core Animation의 GPU 활용)
    flutter-deep-dive                    (Impeller 셰이더 컴파일)

🧬  수렴
    rendering-pipelines-compared
    ↑ 이 레포가 그 비교의 *공통 언어* 를 제공합니다.
      Browser · Compose · SwiftUI · Flutter 가
      같은 GPU 파이프라인을 어떻게 다르게 쓰는지 — 이 레포의 7개 챕터로 풀립니다.
```

---

## 🙏 Reference

- [WebGPU Fundamentals](https://webgpufundamentals.org/)
- [WebGL Fundamentals](https://webglfundamentals.org/)
- [LearnOpenGL](https://learnopengl.com/)
- [The Book of Shaders](https://thebookofshaders.com/)
- [Real-Time Rendering — Akenine-Möller et al.](https://www.realtimerendering.com/)
- [Spector.js — Frame Capture](https://spector.babylonjs.com/)
- [Chrome GPU Documentation](https://www.chromium.org/developers/design-documents/gpu-accelerated-compositing-in-chrome/)
- [WebGPU Specification (W3C)](https://www.w3.org/TR/webgpu/)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"프레임워크로 화면을 그리는 것과, GPU가 픽셀을 어떻게 만드는지 알고 설계하는 것은 다르다"**

</div>
