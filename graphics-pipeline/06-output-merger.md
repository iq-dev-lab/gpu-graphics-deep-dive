# Chapter 2.6. 출력 병합 — 깊이·블렌딩·스텐실

> **🎯 핵심 질문**: 프래그먼트 셰이더가 색을 계산했다고 끝이 아니다. 그 색이 프레임버퍼의 기존 픽셀과 어떻게 결합되는가? Z-buffer는 어떻게 가려진 픽셀을 버리며 early-Z는 왜 가능한가? 알파 블렌딩의 표준 공식은 무엇이고 왜 순서가 중요한가? 스텐실 버퍼는 어디에 쓰이는가?

## 🔍 왜 이게 존재하는가

프래그먼트 셰이더가 출력한 색은 그냥 "후보(candidate)"다. 그 픽셀이 (1) 다른 픽셀 뒤에 가려져 있는지, (2) 이미 있던 색과 합성돼야 하는지, (3) 마스크 영역에 들어맞는지를 결정해야 한다. 이 단계가 **출력 병합(Output Merger, OM)** 또는 **ROP(Raster Operations)**.

이 단계가 없으면 어떤 일이 일어나나? 3D에서 박스 두 개가 겹쳐 있으면 어느 게 앞인지 모르고 그리는 순서에 따라 결과가 바뀐다. UI에서 반투명 카드를 그릴 때 뒤 배경과 알파 블렌딩이 안 되면 카드가 불투명하게 보인다. 이 모든 게 OM의 일.

UI 프레임워크 관점에서 가장 중요한 단계 중 하나. Compose의 `Modifier.alpha(0.5f)`, SwiftUI의 `.opacity(0.5)`, CSS의 `opacity: 0.5` — 모두 OM의 알파 블렌딩 설정을 바꾼다. Z-order(스택 순서), 컷아웃 마스크(`Modifier.clip`), 라운드 코너 마스킹 — 스텐실 또는 블렌딩의 응용.

이 단계는 **고정 함수**다. 우리가 셰이더 코드를 안 쓰지만, **파이프라인 객체에 설정**으로 동작을 결정한다. 잘못 설정하면 그림이 완전히 깨진다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "프래그먼트 셰이더가 끝나면 그 색이 화면에 쓰인다."** 아니다. 깊이 테스트와 블렌딩을 거치고, 통과해야 쓰인다. 통과 못 하면 그 색은 그냥 버려진다.

**오해 2: "Z-buffer 테스트는 셰이더 다음에만 일어난다."** 아니다. **Early-Z**가 가능한 경우 셰이더 *전*에 한다. 가려진 픽셀은 셰이더 자체를 안 돌림. 이게 GPU 최적화의 핵심.

**오해 3: "알파 블렌딩만 켜면 반투명이 잘 그려진다."** 순서가 중요. 반투명 객체는 **뒤에서 앞으로** 정렬해서 그려야 정확. 안 그러면 결과가 그리는 순서에 의존한다.

**오해 4: "스텐실 버퍼는 옛날 기술이다."** 매우 현대적. Compose의 `Modifier.clip(RoundedCornerShape)`, Flutter의 `ClipPath`, 이런 마스킹이 스텐실 또는 비슷한 방식으로 처리된다. 그림자, 미러 반사, 데칼 — 다 스텐실의 응용.

**오해 5: "MRT(Multiple Render Targets)는 OM과 무관하다."** OM이 여러 출력을 동시에 처리한다. Deferred 렌더링에서 G-buffer 만들 때 OM이 4~5개 attachment에 동시에 쓴다.

## ✨ 올바른 이해와 사용

OM의 처리 순서:

```text
[프래그먼트 셰이더 출력 색]
     │
     ▼
┌─────────────────────────┐
│ Pixel Ownership Test    │ (창이 화면 위에 있는지)
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ Scissor Test            │ (지정 영역 안인지)
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ Stencil Test            │ (스텐실 마스크 통과?)
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ Depth Test (late)       │ (Z-buffer 비교)
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ Blending                │ (기존 색과 합성)
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ Color Mask + Write      │ (프레임버퍼에 쓰기)
└──────────┬──────────────┘
           ▼
      [프레임버퍼]
```

WebGPU 파이프라인 설정 예:

```javascript
const pipeline = device.createRenderPipeline({
  // ...
  // 깊이/스텐실 설정
  depthStencil: {
    format: "depth24plus-stencil8",
    depthWriteEnabled: true,
    depthCompare: "less",
    stencilFront: {
      compare: "always",
      passOp: "replace",
      failOp: "keep",
    },
  },
  // 블렌딩 설정
  fragment: {
    module: shader,
    entryPoint: "fs",
    targets: [{
      format: "bgra8unorm",
      blend: {
        // 표준 알파 블렌딩
        color: {
          srcFactor: "src-alpha",
          dstFactor: "one-minus-src-alpha",
          operation: "add",
        },
        alpha: {
          srcFactor: "one",
          dstFactor: "one-minus-src-alpha",
          operation: "add",
        },
      },
      writeMask: GPUColorWrite.ALL,
    }],
  },
});
```

핵심: 깊이/블렌딩/스텐실 모두 **파이프라인 객체의 설정**이지 셰이더 코드가 아니다. 설정 변경 = 새 파이프라인 생성 = 비용 발생. 그래서 UI 프레임워크는 가능하면 파이프라인을 재사용한다.

## 🔬 내부 동작 원리

### Z-buffer와 깊이 테스트

깊이 버퍼는 화면 크기의 추가 버퍼로, 각 픽셀에 "현재 가장 가까운 깊이값"을 저장.

```text
프래그먼트가 들어오면:
  if (frag.z < depthBuffer[x,y]):       // less 비교 (기본)
    pass → 셰이더 결과 채택 → depthBuffer[x,y] = frag.z
  else:
    fail → 셰이더 결과 폐기
```

깊이 비교 함수는 설정 가능: `less`, `less-equal`, `greater`, `equal`, `not-equal`, `always`, `never`. UI는 보통 `always` (깊이 무시) 또는 `less-equal`.

### Early-Z의 동작

```text
일반 (Late-Z):
  [정점] → [셰이더] → [깊이 테스트] → [블렌딩] → [쓰기]
                ↑
                매우 비쌈, 가려져도 실행됨

Early-Z:
  [정점] → [깊이 테스트] → [셰이더] → [블렌딩] → [쓰기]
              ↑
              가려지면 셰이더 자체를 안 실행
```

Early-Z가 가능한 조건:
1. 셰이더가 `discard` 안 씀
2. 셰이더가 깊이 출력 안 함 (`@builtin(frag_depth)`)
3. 알파 to coverage 안 씀
4. 셰이더 부작용(side effect, storage write) 없음

UI에서 불투명 카드를 그릴 때 early-Z가 잘 작동하면, 뒤에 가려진 카드의 셰이더는 아예 안 돈다. 그래서 **opaque pass를 가까운 것부터 뒤로(front-to-back) 정렬**하면 효율적.

### Hi-Z 최적화

더 공격적인 최적화. 화면을 8×8 또는 16×16 타일로 나누고 각 타일의 "가장 가까운 깊이"를 별도 캐시에 저장. 들어오는 프래그먼트의 깊이가 그 타일의 캐시값보다 멀면 전체 타일을 한 번에 폐기.

```text
Hi-Z 캐시 (각 칸 = 8x8 픽셀):
┌─────┬─────┬─────┐
│ 0.3 │ 0.5 │ 0.9 │  각 값 = 해당 타일의 nearest depth
├─────┼─────┼─────┤
│ 0.4 │ 0.6 │ 1.0 │
└─────┴─────┴─────┘

깊이 0.7인 프래그먼트가 (0,0) 타일에 들어오면:
  0.7 > 0.3 → 가려질 가능성 있음 → 자세히 검사
깊이 0.7인 프래그먼트가 (2,0) 타일에 들어오면:
  0.7 < 0.9 → 통과 가능 → 자세히 검사
```

### 알파 블렌딩 공식

표준 over 연산:

```text
result = src_color * src_alpha + dst_color * (1 - src_alpha)
result.a = src_alpha + dst_alpha * (1 - src_alpha)
```

`src`는 프래그먼트 셰이더 출력, `dst`는 프레임버퍼에 이미 있던 색.

```text
예: 빨강(α=1)에 반투명 초록(α=0.5)을 그리면:
  src = (0, 1, 0), src_α = 0.5
  dst = (1, 0, 0)
  result = (0, 1, 0)*0.5 + (1, 0, 0)*0.5 = (0.5, 0.5, 0)
```

WebGPU에서 표준 블렌딩 설정:

```javascript
blend: {
  color: { srcFactor: "src-alpha", dstFactor: "one-minus-src-alpha", operation: "add" },
  alpha: { srcFactor: "one", dstFactor: "one-minus-src-alpha", operation: "add" },
}
```

다른 모드:
- **Additive**: `srcFactor: "one", dstFactor: "one"` — 빛, 파티클.
- **Multiply**: `srcFactor: "dst-color", dstFactor: "zero"` — 그림자.
- **Premultiplied alpha**: `srcFactor: "one", dstFactor: "one-minus-src-alpha"` — 색이 미리 알파에 곱해진 형태. UI 표준.

### 블렌딩과 그리기 순서

블렌딩이 켜져 있고 반투명 객체가 있으면 **순서가 결과를 결정**.

```text
배경 → 카드 A (α=0.5) → 카드 B (α=0.5)  vs
배경 → 카드 B (α=0.5) → 카드 A (α=0.5)

두 결과가 다름.
```

UI 프레임워크는 반투명 객체를 **뒤에서 앞으로 그리는 순서**를 유지한다. Compose의 그리기 순서, SwiftUI의 ZStack 순서 — 다 의미 있다.

### 스텐실 버퍼

깊이 버퍼와 같은 메모리에 보통 8비트 추가. 임의의 영역 마스크용.

```text
스텐실 사용 패턴 (UI 라운드 코너 마스킹):
  1. 라운드 사각형 모양을 스텐실 버퍼에 "1"로 그림
  2. 카드 내용을 그릴 때 "스텐실이 1인 곳에만 그려라" 설정
  3. 라운드 모양 안에만 픽셀이 그려짐
```

WebGPU 설정:

```javascript
stencilFront: {
  compare: "equal",    // 스텐실이 reference와 같을 때만 통과
  passOp: "keep",      // 통과 시 스텐실 유지
  failOp: "keep",
  depthFailOp: "keep",
},
// pass.setStencilReference(1) 로 reference 설정
```

응용:
- **마스킹**: UI clip 영역.
- **그림자 볼륨**: 스텐실 섀도우.
- **포털/미러**: 특정 영역에만 렌더.
- **데칼**: 특정 표면에만 텍스처.

### ROP 단계와 프레임버퍼 쓰기

OM 단계 끝에서 색은 프레임버퍼에 쓰인다. ROP는 색 변환(sRGB→linear→sRGB), 컬러 마스크, swizzle 등을 처리. 모바일 TBDR은 타일 메모리(on-chip)에 모든 픽셀을 누적하고 마지막에 한 번에 VRAM에 쓴다 — 메모리 대역폭 절감.

## 💻 실험으로 확인하기

**실험 1: 깊이 테스트와 그리기 순서**

3D 박스 두 개를 그리되, 깊이 테스트를 끄고 켜서 비교.

```javascript
// 깊이 테스트 OFF — 뒤 박스가 앞을 가림 (그리기 순서대로)
depthStencil: { depthCompare: "always", depthWriteEnabled: false }

// 깊이 테스트 ON — 실제 깊이대로 정렬
depthStencil: { depthCompare: "less", depthWriteEnabled: true }
```

**실험 2: 알파 블렌딩 순서 효과**

같은 반투명 사각형 두 개를 순서 바꿔 그려보기.

```javascript
// 순서 A: 빨강 먼저, 초록 위에
pass.setBindGroup(0, redBG); pass.draw(6);
pass.setBindGroup(0, greenBG); pass.draw(6);

// 순서 B: 초록 먼저, 빨강 위에
pass.setBindGroup(0, greenBG); pass.draw(6);
pass.setBindGroup(0, redBG); pass.draw(6);
```

겹치는 영역의 색이 다르다. UI에서 카드 순서가 시각적으로 다른 이유.

**실험 3: Early-Z 효과 측정**

매우 비싼 프래그먼트 셰이더 만들고, 같은 화면에 큰 사각형 두 개를 다른 순서로 그려본다.

```wgsl
// 매우 비싼 셰이더
@fragment
fn fs() -> @location(0) vec4f {
  var v = vec3f(0.5);
  for (var i = 0u; i < 1000u; i = i + 1u) {
    v = sin(v) * 0.5 + 0.5;
  }
  return vec4f(v, 1.0);
}
```

순서 A: 가까운 사각형 먼저 → 멀리 있는 사각형은 early-Z 컬링 → 빠름.
순서 B: 멀리 있는 사각형 먼저 → 둘 다 셰이더 실행 → 2배 느림.

**실험 4: 스텐실로 둥근 마스크**

원형 모양을 스텐실 버퍼에 쓰고, 사진을 그릴 때 그 안에만 보이게.

```javascript
// Pass 1: 원형을 stencil=1로
pipeline1: stencilFront: { compare: "always", passOp: "replace" }
// reference = 1

// Pass 2: 사진을 stencil==1인 곳에만
pipeline2: stencilFront: { compare: "equal", passOp: "keep" }
// reference = 1
```

Spector.js나 RenderDoc(WebGPU 미지원, native만)으로 OM 단계의 입력/출력을 확인 가능.

## ⚡ 성능 임팩트

OM은 고정 함수라 보통 빠르지만 다음이 중요.

- **Early-Z 활용**: 정렬과 셰이더 패턴에 따라 셰이더 실행 자체가 줄어 매우 큰 효과.
- **블렌딩 대역폭**: 매 픽셀 쓰기마다 기존 색을 읽어야 함. 대역폭이 픽셀 수 × 2.
- **MRT 비용**: render target이 N개면 메모리 대역폭 N배.
- **Stencil/Depth 압축**: 모던 GPU가 자동으로 압축, 보통 1:4~1:8 비율.

UI에서 큰 비용은 **불필요한 블렌딩**. 불투명한 카드도 블렌딩이 켜진 파이프라인으로 그리면 매 픽셀 read-modify-write. 블렌딩 끄고 그리면 write만. 모바일에서 큰 차이.

**오버드로 줄이기**:
- Opaque pass: 가까운 것부터 뒤로 → early-Z 활용.
- Transparent pass: 먼 것부터 앞으로 → 블렌딩 정확.

## 🤔 트레이드오프

**Z-buffer 정밀도**: 16bit, 24bit, 32bit-float. 정밀도 ↑ → 메모리·대역폭 ↑. UI는 16bit로도 충분.

**Reverse-Z**: 멀리 갈수록 정밀도가 떨어지는 표준 Z의 단점을 깊이 비교를 뒤집어(near=1, far=0) 해결. 게임에서 보편적, UI는 보통 안 씀.

**Forward vs Forward+ vs Deferred**: 모든 라이팅을 셰이더에서 vs G-buffer 만들고 라이팅 패스 분리. UI는 거의 forward.

**Hardware vs Programmable Blending**: OM 블렌딩은 고정. 더 복잡한 blending(예: oklab 색 공간)은 셰이더에서 직접. 단 dst를 read해야 하니 dual-source blending이나 framebuffer fetch 필요.

## 📌 핵심 정리

1. OM은 고정 함수 단계. 셰이더 결과를 프레임버퍼와 합치는 로직.
2. Early-Z는 가려진 픽셀의 셰이더 실행을 회피하는 핵심 최적화 — discard와 깊이 출력은 이를 깨뜨림.
3. 알파 블렌딩 표준: `src*α + dst*(1-α)`. 순서가 결과에 영향.
4. 스텐실 버퍼는 UI 마스킹·라운드 코너·복잡한 영역 처리에 활용.
5. 불투명은 가까운 것부터, 반투명은 먼 것부터 — UI의 그리기 순서 원칙.

## 🤔 생각해볼 문제

- Compose의 `Modifier.clip(RoundedCornerShape(16.dp))`는 GPU에서 어떻게 구현되는가? 스텐실? 셰이더에서 SDF 검사? 두 방식의 트레이드오프는?
- 모바일 TBDR에서 OM은 타일 메모리(on-chip)에서 처리된다. 이게 알파 블렌딩의 대역폭 비용을 어떻게 바꾸나? 데스크톱 IMR과 비교해보자.
- "Opaque pass는 front-to-back, transparent pass는 back-to-front"가 표준이지만, OIT(Order-Independent Transparency) 같은 기법이 왜 등장했나? 어떤 상황에서 정렬이 어려운가?

---

<div align="center">

[← 이전: 프래그먼트 셰이더](./05-fragment-shader.md) | [🏠 홈](../README.md) | [다음: 셰이더 언어 GLSL/WGSL →](../shader-programming/01-shader-language-basics.md)

</div>
