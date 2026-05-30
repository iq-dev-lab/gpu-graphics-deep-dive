# Chapter 4.5. 프레임버퍼와 오프스크린 렌더링

> **🎯 핵심 질문**: 화면에 보이는 픽셀은 결국 어딘가의 메모리에 쓰여진 색 값이다. 그 "어딘가"가 곧 프레임버퍼인데, 왜 화면에 직접 그리지 않고 오프스크린 텍스처에 한 번 그린 뒤 다시 그것을 입력으로 써서 또 그릴까? 블러, 그림자, bloom 같은 효과는 왜 단일 패스로 안 되는가? UI 합성기(compositor)가 layer를 따로 그리는 이유와 같은 원리인가?

## 🔍 왜 이게 존재하는가

GPU의 출력은 결국 **하나의 메모리 영역에 픽셀 값을 쓰는 것**이다. 이 메모리 영역이 **프레임버퍼(framebuffer)** — 색 버퍼, 깊이 버퍼, 스텐실 버퍼의 묶음이다. 보통 화면에 표시되는 메인 프레임버퍼는 **swap chain**의 백버퍼이고, 우리가 만든 임의의 텍스처로 향하는 것이 **오프스크린 프레임버퍼(Framebuffer Object, FBO)** 또는 WebGPU 용어로 **render target**.

왜 오프스크린이 필요한가? 많은 효과가 **여러 패스**를 요구하기 때문이다.

- **블러(Gaussian blur)**: 가로 1패스 + 세로 1패스 (분리 가능 필터). 중간 결과를 텍스처에 저장해야 한다.
- **Bloom**: 밝은 영역만 추출 → 다운샘플 → 블러 → 합성. 4~5 패스.
- **그림자**: 광원 시점에서 깊이 텍스처 렌더 → 카메라 시점에서 그 깊이 텍스처를 입력으로 사용.
- **반사**: 반사 시점에서 한 번 그리고 → 반사 표면에 그 결과를 텍스처로 적용.
- **포스트 프로세싱**: 톤매핑, FXAA, color grading 모두 "렌더된 결과를 다시 텍스처로 입력".

UI 합성기가 정확히 같은 일을 한다. 브라우저가 `transform`, `opacity`, `filter` 가 걸린 element를 별도 layer 텍스처에 한 번 그리고, 합성 단계에서 그 텍스처들을 화면에 모은다. **iOS의 Core Animation, Android의 RenderNode, Flutter의 BackdropFilter** 모두 같은 오프스크린 패스를 만든다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "프레임버퍼 = 화면. 둘이 같은 거 아닌가?"**
화면(swap chain)은 프레임버퍼의 **특수한 한 종류**일 뿐. 일반적인 프레임버퍼는 어떤 텍스처(또는 텍스처 묶음)든 될 수 있다. 화면도 결국 텍스처다.

**오해 2: "오프스크린 패스 추가는 거의 무료지."**
오프스크린 텍스처 한 장 = **메모리 + GPU 시간 + 대역폭**. 1080p RGBA8 한 장 = 8MB. 그걸 채우는 데 1~3ms. 그리고 다시 읽는 데 또 대역폭. 모바일에서 풀스크린 오프스크린 패스 1개 = 프레임의 10~20%.

**오해 3: "타일 GPU에서도 오프스크린은 일반 GPU랑 똑같이 동작하지."**
모바일 타일 GPU는 **on-chip tile memory**에서 한 패스를 끝낸 후 메인 메모리로 한 번에 flush한다. 오프스크린 텍스처를 만드는 순간 **tile memory → main memory → tile memory** 라운드 트립이 강제됨. Vulkan에는 이를 위해 **subpass + input attachment** 개념이 있어 같은 tile memory에서 여러 패스를 이어 처리할 수 있다.

**오해 4: "MSAA가 켜진 컬러 버퍼를 그냥 텍스처로 샘플링할 수 있겠지."**
MSAA 텍스처는 픽셀당 4~8개의 샘플을 가진다. 일반 텍스처 샘플러로 못 읽음. **resolve 패스**로 평균을 내서 단일 샘플 텍스처로 변환해야 함 → 추가 대역폭.

**오해 5: "포스트 프로세싱 효과 7개 적용하려면 7번 그려야지."**
가능하면 **하나의 큰 셰이더로 합치는 것**이 정답. 대역폭이 7배 줄어든다 (uber shader, fused passes).

## ✨ 올바른 이해와 사용

### 프레임버퍼의 구성

```
프레임버퍼 = {
  color attachments: [ texture A, texture B, ... ],  // MRT
  depth attachment:    texture D,
  stencil attachment:  texture S (보통 D와 packed)
}
```

WebGPU에서는 `GPURenderPassDescriptor`로 표현:

```js
const passDesc = {
  colorAttachments: [{
    view: offscreenTexture.createView(),
    loadOp: 'clear',
    storeOp: 'store',
    clearValue: { r: 0, g: 0, b: 0, a: 1 },
  }],
  depthStencilAttachment: {
    view: depthTexture.createView(),
    depthLoadOp: 'clear',
    depthStoreOp: 'store',
    depthClearValue: 1.0,
  },
};
const pass = encoder.beginRenderPass(passDesc);
```

### Multi-Render Target (MRT)

한 셰이더가 여러 텍스처에 동시 출력. 디퍼드 렌더링의 G-buffer에 필수.

```wgsl
struct GBufferOut {
  @location(0) albedo:   vec4<f32>,
  @location(1) normal:   vec4<f32>,
  @location(2) material: vec4<f32>,
};

@fragment
fn main() -> GBufferOut {
  return GBufferOut(albedo, normal, material);
}
```

한 번의 픽셀 셰이더 실행으로 3개 텍스처에 동시 쓰기.

### 다중 패스: Gaussian Blur 예시

```
패스 1 (씬 렌더):
  씬 → render to texture A (1920×1080)

패스 2 (가로 블러):
  texture A → render to texture B
  셰이더: 가로 9샘플 가중 평균

패스 3 (세로 블러):
  texture B → render to swap chain
  셰이더: 세로 9샘플 가중 평균
```

분리 가능 필터(separable filter)로 81샘플(9×9 2D)을 18샘플(9+9)로 줄임. 대신 **중간 텍스처 1개 + 패스 2개**가 필요.

### 다운샘플 + Bloom 파이프라인

```
씬 (1920×1080)
  ↓ bright pass (밝은 픽셀만 추출)
밝기맵 (1920×1080)
  ↓ 다운샘플 → 960×540
  ↓ 다운샘플 → 480×270
  ↓ 다운샘플 → 240×135
  ↓ 각 단계 블러
  ↓ 업샘플 + 더하기
Bloom 결과 (1920×1080)
  ↓ 씬과 합성
최종
```

작은 해상도에서 블러가 큰 반경 효과를 싸게 구현. UI의 backdrop-filter blur가 정확히 이 패턴.

### Tile-based GPU와 Subpass

모바일 GPU(Adreno, Mali, Apple GPU):

```
일반:
  pass1 → main memory (flush) → pass2 → main memory ...

Tile (subpass merging):
  tile memory에서 pass1 → pass2 → 최종 결과만 main memory flush
```

WebGPU는 아직 subpass 명시적 지원 없음. 드라이버가 자동 fusion하는 경우 있음. Vulkan은 `VkSubpassDescription`으로 명시.

## 🔬 내부 동작 원리

### Load/Store Op의 진짜 의미

```
loadOp: 'load'   → 이전 프레임 텍스처 내용을 메인 메모리에서 읽음 (대역폭 비용)
loadOp: 'clear'  → tile memory에 상수 값으로 초기화 (대역폭 0)
loadOp: 'undefined' → 아무것도 안 함, 셰이더가 모든 픽셀 덮어쓴다고 가정

storeOp: 'store'   → tile memory → 메인 메모리 flush
storeOp: 'discard' → tile memory 버림, 메인 메모리 안 쓴다
```

모바일에서는 **`loadOp: 'clear'` + `storeOp: 'discard'`** 조합이 대역폭을 폭발적으로 절감. 깊이 버퍼는 거의 항상 discard 가능 (다음 프레임에 새로 clear).

### 깊이 버퍼와 Early-Z

깊이 버퍼는 단순한 텍스처지만, GPU는 픽셀 셰이더 실행 **전에** 깊이 테스트를 해 가려진 픽셀을 컬링한다(Early-Z). 깊이 버퍼를 input texture로 읽기 시작하면 GPU가 Early-Z를 끔 → 셰이더 비용이 폭발.

### Resolve와 MSAA

```
MSAA color attachment (4 samples/pixel)
        ↓ resolve
single-sample texture (1 sample/pixel)
```

resolve는 **subpass 끝에서 자동 평균** 처리. 별도 명령 불필요. 단, 메모리 4배 + 대역폭 4배.

### Render Target의 메모리 구조

```
1920×1080 RGBA8: 1920 × 1080 × 4 = 8,294,400B ≈ 8MB

기본 swap chain (3장):           24MB
+ depth buffer (D24S8 4B):        8MB
+ offscreen for blur half-res:    2MB
+ MSAA 4x color:                 32MB
+ G-buffer 3 attachments:        24MB
─────────────────────────────────
풀스크린 렌더 메모리 합계:        ~90MB
```

모바일 8GB 디바이스에서도 무시 못 할 양.

### 합성기와 Render Layer

브라우저:
```
DOM tree
  → 일부 element가 own layer (transform, opacity, filter)
  → 각 layer는 오프스크린 텍스처에 그려짐
  → 합성 패스가 layer 텍스처들을 swap chain에 합침
```

`will-change: transform`은 "이 element를 별도 layer로 미리 만들어두라"는 hint. 메모리 사용 ↑ 대신 transform 변경 시 다시 그리지 않아도 됨.

## 💻 실험으로 확인하기

### 실험 1: 단일 패스 vs 다중 패스 블러

- A: 픽셀 셰이더에서 9×9 = 81 텍셀 직접 샘플
- B: 가로 9 + 세로 9 = 18 텍셀, 2 패스
- C: 다운샘플 → 4×4 = 16 텍셀, 3 패스

GPU 시간 측정: A > B > C 순으로 줄어듦. 단, C는 textuee 메모리 추가.

### 실험 2: loadOp 영향

같은 풀스크린 패스를 `loadOp: 'load'` vs `'clear'` vs `'undefined'`로 변경. 모바일 GPU 프로파일러로 메모리 트래픽 측정. clear/undefined가 30~50% 절감.

### 실험 3: MRT vs 여러 패스

G-buffer 3 attachment를 (a) 한 셰이더로 동시 출력 vs (b) 3번 별도 패스로 출력. 픽셀 셰이더 비용이 한 번이라 (a)가 2~3배 빠름.

### 실험 4: UI 합성 시뮬레이션

WebGPU로 (a) 10개 element를 각각 오프스크린에 그린 후 합성 vs (b) 한 패스에 모두 그림. 메모리·대역폭·시간 차이.

## ⚡ 성능 임팩트

| 항목 | 비용 |
|---|---|
| 1920×1080 RGBA8 텍스처 메모리 | 8MB |
| 풀스크린 패스 한 번 그림 | 1~3ms (GPU) |
| 풀스크린 텍스처 read (모바일) | 1080p × 60fps = 500MB/s |
| loadOp clear 대신 load | +6MB/frame 대역폭 |
| MSAA 4× resolve | +24MB/frame 대역폭 |
| 블러 9×9 단일 패스 | 81 텍셀 read/pixel |
| 블러 분리 (9+9) | 18 텍셀 read/pixel (4.5×) |
| Bloom 다운샘플 체인 | 작은 해상도 → 거의 무료 |
| 모바일 tile→main flush | 풀스크린 ~1ms |
| UI layer 추가 | 8MB + 1ms / layer |

`backdrop-filter: blur(10px)` 한 줄이 풀스크린 블러 패스를 트리거 → 모바일에서 5~10% GPU 시간 소모. 디자인 결정 하나가 GPU 부하를 좌우한다.

## 🤔 트레이드오프

**Direct 렌더링 vs Offscreen**
- Direct: 메모리 최소, 다중 패스 불가.
- Offscreen: 자유로운 효과, 메모리·대역폭 비용.

**해상도 vs 품질 (다운샘플 활용)**
- 풀해상도 블러: 정확, 느림.
- 1/4 다운샘플 블러: 16배 빠름, 약간의 디테일 손실. 대부분의 큰 블러에 충분.

**Single Pass(uber) vs Multi Pass**
- Single pass: 텍스처 read 한 번. 셰이더 복잡, 분기 비용.
- Multi pass: 단순 셰이더, 중간 텍스처 메모리. 디버깅 쉬움.

**MRT vs 다중 패스**
- MRT: 픽셀 셰이더 1회. attachment 수 한계 (보통 8).
- 다중 패스: 셰이더 단순, GPU 시간 N배.

**Tile-friendly load/store**
- `clear + discard`: 모바일 대역폭 폭발 절감.
- `load + store`: 호환성 좋음, 데스크톱 차이 적음.

## 📌 핵심 정리

- **프레임버퍼는 color/depth/stencil attachment의 묶음**, 화면은 그중 하나의 특수 형태.
- 오프스크린 렌더 타깃은 **블러·bloom·그림자·반사·UI layer** 등 다중 패스 효과의 핵심 인프라.
- **MRT**로 한 픽셀 셰이더가 여러 attachment에 동시 출력 (G-buffer의 기반).
- **loadOp/storeOp**의 선택이 모바일 대역폭에 결정적 — `clear + discard`가 절약 황금률.
- 분리 가능 필터(가로 + 세로)와 **다운샘플 체인**으로 큰 효과를 싸게 구현.
- UI 합성기는 본질적으로 layer 텍스처를 오프스크린에 만드는 동일한 메커니즘.
- `backdrop-filter`, `will-change`, `transform: translateZ(0)` 같은 hint는 모두 layer 생성·합성 비용을 트리거.

## 🤔 생각해볼 문제

1. 모바일에서 `backdrop-filter: blur(20px)`이 걸린 element가 화면을 가득 채울 때 GPU가 실제로 처리하는 단계를 모두 적어보자. 어떤 단계가 가장 비싼가?
2. 같은 씬에 1920×1080 G-buffer(albedo+normal+material) 3장이 필요하다. 데스크톱 GPU에서는 MRT가 자연스럽지만, 모바일 tile GPU에서는 어떤 점을 추가로 고려해야 할까?
3. 브라우저가 100개의 `will-change: transform` element를 만났을 때 layer를 모두 생성하면 메모리·합성 비용이 폭발한다. 합성기는 어떻게 layer 수를 제한·재사용하는가? (힌트: layer squashing)

---

<div align="center">

[← 이전: 리소스 바인딩](./04-resource-binding.md) | [🏠 홈](../README.md) | [다음: WebGL 상태 머신 모델 →](../webgl-to-webgpu/01-webgl-state-machine.md)

</div>
