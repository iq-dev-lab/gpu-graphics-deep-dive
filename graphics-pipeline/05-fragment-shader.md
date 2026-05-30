# Chapter 2.5. 프래그먼트 셰이더 — 픽셀당 색 결정

> **🎯 핵심 질문**: 프래그먼트 셰이더는 왜 GPU에서 가장 무거운 단계인가? 텍스처 샘플링(sampling)은 왜 그렇게 비싸며 캐시는 어떻게 도와주는가? 그리고 derivative 함수(dFdx/dFdy)는 왜 2×2 quad가 필요하고, 그게 동적 분기와 어떻게 충돌하는가?

## 🔍 왜 이게 존재하는가

지금까지의 파이프라인: 정점 셰이더 → 프리미티브 조립 → 클리핑 → 래스터화. 여기까지 거치면 우리는 **각 픽셀에서 보간된 속성**(UV, 색, 노멀, world position 등)을 갖는다. 하지만 아직 색은 결정되지 않았다. "이 픽셀이 어떤 색이어야 하는가"를 계산하는 게 **프래그먼트 셰이더(fragment shader)**.

프래그먼트 셰이더는 픽셀당 호출되며, 화면 픽셀이 수백만이라 호출 수가 압도적이다. FHD에 60fps면 1초에 1.2억 번 이상. 그래서 이 단계는 **거의 항상 GPU의 병목**이다.

왜 프로그래머블해야 하는가? 색 결정 알고리즘은 무한히 다양하다. 단순 색칠, 텍스처 매핑, 라이팅(Phong/PBR), 그림자, 굴절, 토닝, 후처리 효과(blur, bloom, color grading)… 이 모든 게 프래그먼트 셰이더 코드로 표현된다. 고정 함수로는 불가능.

UI 프레임워크 관점에서도 핵심이다. Compose의 `Modifier.shadow`는 그림자를 그리는 프래그먼트 셰이더를 활성화한다. SwiftUI의 `Color.gradient`는 그라데이션 셰이더. Flutter의 `BackdropFilter`는 화면을 다시 한 번 프래그먼트 셰이더로 처리하는 후처리. 카드 모서리 둥글기(`rounded corners`)도 SDF 기반 프래그먼트 셰이더. **UI가 예뻐 보이는 거의 모든 디테일은 이 단계에서 일어난다.**

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "프래그먼트 셰이더는 모든 픽셀에 한 번씩 돈다."** 실은 **모든 픽셀의 모든 그려진 삼각형마다** 돈다. 오버드로가 일어나면 같은 픽셀에 여러 번 호출. 그래서 프래그먼트 셰이더 비용은 픽셀 수 × 평균 오버드로.

**오해 2: "셰이더가 짧으면 빠르다."** 명령 수만 적다고 빠르지 않다. **텍스처 샘플링과 메모리 접근**이 압도적이다. 단순한 `textureSample` 한 번이 산술 연산 50개보다 더 비쌀 수 있다. 캐시 미스가 나면 100배 더 비싸진다.

**오해 3: "if문은 항상 비싸다."** 정확히는 **워프 다이버전스(warp divergence)**가 비싸다. 같은 워프(32~64 픽셀) 안에서 모든 픽셀이 같은 가지를 타면 비용 없음. 다른 가지를 타면 둘 다 실행하고 결과만 선택 — 비용 2배.

**오해 4: "dFdx/dFdy는 옵션이다."** 텍스처 샘플링이 자동으로 derivative를 계산해 mipmap LOD를 결정한다. 즉, **모든 텍스처 샘플링이 암묵적으로 derivative를 쓴다**. 그래서 동적 분기 안에서 텍스처 샘플링을 하면 GPU가 경고하거나 잘못된 LOD를 쓴다.

**오해 5: "discard는 early-Z 같은 최적화다."** 정반대. `discard`는 픽셀을 버리지만, **early-Z 최적화를 깨뜨린다**. 셰이더를 다 돌려야 discard 여부를 알기 때문에 깊이 테스트를 미리 못 한다. 알파 테스트 셰이더가 비싼 이유.

## ✨ 올바른 이해와 사용

프래그먼트 셰이더의 표준 구조:

```wgsl
@group(0) @binding(0) var albedoTex: texture_2d<f32>;
@group(0) @binding(1) var samp: sampler;
@group(0) @binding(2) var<uniform> lights: LightsUBO;

struct FInput {
  @location(0) uv: vec2f,
  @location(1) normal: vec3f,
  @location(2) worldPos: vec3f,
};

@fragment
fn fs_main(in: FInput) -> @location(0) vec4f {
  // 1. 텍스처 샘플 (가장 비쌈)
  let baseColor = textureSample(albedoTex, samp, in.uv);
  
  // 2. 라이팅 계산
  let n = normalize(in.normal);
  let l = normalize(lights.dir);
  let diffuse = max(dot(n, l), 0.0);
  
  // 3. 합성
  let finalColor = baseColor.rgb * diffuse;
  
  return vec4f(finalColor, baseColor.a);
}
```

GLSL 비교:

```glsl
#version 450
layout(set=0, binding=0) uniform texture2D albedoTex;
layout(set=0, binding=1) uniform sampler samp;
layout(location=0) in vec2 vUv;
layout(location=0) out vec4 outColor;
void main() {
  vec4 c = texture(sampler2D(albedoTex, samp), vUv);
  outColor = c;
}
```

좋은 프래그먼트 셰이더의 원칙:
1. **텍스처 샘플링을 최소화** — 캐시 친화적인 UV 패턴으로.
2. **분기 최소화 또는 균일화** — 같은 워프 픽셀들이 같은 가지 타도록.
3. **계산을 정점 셰이더로 옮길 수 있으면 옮긴다** — 픽셀 수 >>> 정점 수.
4. **early-Z 친화적 설계** — `discard` 자제, 깊이 출력 안 함.

UI 프레임워크의 셰이더는 보통 단순하다 — 단색, 그라데이션, 텍스처 한두 개, 둥근 모서리 SDF 정도. 비싼 셰이더는 그림자(soft shadow), 흐림(blur), backdrop filter.

## 🔬 내부 동작 원리

### 픽셀당 병렬 + Quad 단위 디스패치

프래그먼트 셰이더는 픽셀 수만큼 호출되지만, 실제로는 **2×2 quad 단위**로 묶여 실행된다. 4개 픽셀이 한 SIMD 그룹.

```text
하나의 SM이 처리하는 픽셀들:
┌────────┬────────┬────────┐
│  Q0    │  Q1    │  Q2    │
│ ┌──┬──┐│ ┌──┬──┐│ ┌──┬──┐│
│ │P0│P1││ │P0│P1││ │P0│P1││  각 Q = 2x2 quad = 4픽셀
│ ├──┼──┤│ ├──┼──┤│ ├──┼──┤│  여러 Quad가 워프(32~64)로 묶임
│ │P2│P3││ │P2│P3││ │P2│P3││
│ └──┴──┘│ └──┴──┘│ └──┴──┘│
└────────┴────────┴────────┘
```

이게 derivative 계산을 가능하게 한다.

### dFdx/dFdy의 비밀

`dFdx(v)`는 "옆 픽셀의 v와 이 픽셀의 v의 차이"다. 옆 픽셀이 있어야 계산되니까 quad가 필요.

```text
quad에서:
  ┌────┬────┐
  │P0  │P1  │   dFdx(v)는 P1.v - P0.v (또는 평균)
  ├────┼────┤   dFdy(v)는 P2.v - P0.v
  │P2  │P3  │
  └────┴────┘
```

용도:
- **텍스처 mip-level 선택**: UV의 변화율로 "얼마나 축소된 텍스처를 가져올지" 결정.
- **edge detection**: 노멀의 변화율로 edge 표현.
- **anti-aliasing**: 변에서의 변화율로 부드럽게.

문제: **동적 분기 안에서 derivative를 쓰면 안 된다**. 같은 quad의 4픽셀이 다른 가지를 타면 옆 픽셀의 값이 정의되지 않음.

```wgsl
// 위험한 코드
if (someCondition) {
  let c = textureSample(tex, samp, uv);  // derivative 자동 사용
  // someCondition이 quad 내에서 갈리면 LOD가 잘못 계산됨
}
```

해결: 조건을 quad 단위로 균일하게 만들거나, `textureSampleLevel`로 LOD를 명시.

### 텍스처 샘플링의 실제 비용

텍스처 샘플링은 다음을 수행한다:

```text
1. UV → 텍셀 좌표 변환
2. mip-level 결정 (dFdx/dFdy 사용)
3. 4개(or 8개) 텍셀 가져오기 (bilinear/trilinear)
4. 보간 (filtering)
5. 결과 반환
```

각 단계가 메모리 접근을 동반. 캐시(L1, L2)에 있으면 빠르고, 없으면 VRAM까지 가야 한다 (100+ 사이클).

```text
샘플링 비용:
  L1 hit: 1-5 사이클
  L2 hit: 20-30 사이클
  VRAM:   200-400 사이클 (대역폭 의존)
```

캐시 친화도: 인접한 픽셀이 인접한 텍셀을 읽으면 캐시 잘 맞음. UV가 무작위면(noise lookup) 캐시 미스 다수.

### Latency Hiding과 Occupancy

GPU는 텍스처 샘플링의 긴 대기 시간을 **다른 워프로 전환**해서 숨긴다. SM에 워프가 많이 적재돼 있을수록(=occupancy 높을수록) 대기 시간 잘 숨음.

```text
워프 A: textureSample 시작 → 대기
            ↓ SM이 워프 전환
워프 B: 산술 연산 실행 ━━━━
            ↓ 워프 B 끝나면
워프 C: 산술 연산 실행 ━━━━
            ↓ 워프 A 데이터 도착
워프 A: 결과 사용 ━━━━
```

레지스터를 많이 쓰는 셰이더는 워프 적재량이 줄어 occupancy가 낮아진다. 짧고 단순한 셰이더가 빠른 이유.

### Early-Z와 Late-Z

깊이 테스트는 원래 프래그먼트 셰이더 다음 단계(출력 병합)에서 한다. 하지만 셰이더가 깊이를 안 바꾸면 GPU가 미리(early-Z) 한다.

```text
Early-Z 가능 조건:
  - discard 안 함
  - gl_FragDepth/builtin(frag_depth) 출력 안 함
  - 알파 테스트 안 함

이 조건을 만족하면:
  픽셀 깊이 검사 먼저 → 실패하면 셰이더 자체를 안 돌림
```

`discard`나 깊이 출력이 있으면 GPU가 셰이더를 끝까지 돌려야 하므로 early-Z 불가. 자세한 건 다음 챕터.

## 💻 실험으로 확인하기

기본 텍스처 매핑 + 라이팅 셰이더:

```javascript
const shader = `
@group(0) @binding(0) var tex: texture_2d<f32>;
@group(0) @binding(1) var samp: sampler;

struct VOut {
  @builtin(position) pos: vec4f,
  @location(0) uv: vec2f,
  @location(1) normal: vec3f,
};

@vertex
fn vs(@location(0) p: vec3f, @location(1) uv: vec2f, @location(2) n: vec3f) -> VOut {
  var o: VOut;
  o.pos = vec4f(p, 1.0);
  o.uv = uv;
  o.normal = n;
  return o;
}

@fragment
fn fs(in: VOut) -> @location(0) vec4f {
  let albedo = textureSample(tex, samp, in.uv);
  let light = max(dot(normalize(in.normal), vec3f(0, 1, 0)), 0.2);
  return vec4f(albedo.rgb * light, albedo.a);
}
`;
```

이걸 베이스로 실험.

**실험 1: 셰이더 복잡도 vs FPS**

`fs` 안에 인공적으로 계산을 추가해서 FPS 변화 측정.

```wgsl
@fragment
fn fs(in: VOut) -> @location(0) vec4f {
  var c = textureSample(tex, samp, in.uv).rgb;
  // 100번 반복되는 비싼 연산
  for (var i = 0u; i < 100u; i = i + 1u) {
    c = sin(c) * 0.5 + 0.5;
  }
  return vec4f(c, 1.0);
}
```

FHD 화면이면 200만 픽셀 × 100번 sin = 2억 sin/프레임. FPS가 폭락한다.

**실험 2: dFdx 시각화**

```wgsl
@fragment
fn fs(in: VOut) -> @location(0) vec4f {
  let dx = dpdx(in.uv);
  let dy = dpdy(in.uv);
  let edge = length(dx) + length(dy);  // 변화율
  return vec4f(vec3f(edge * 50.0), 1.0);
}
```

UV 변화가 큰 곳(텍스처가 빠르게 변하는 곳, 즉 멀리 있는 곳)이 밝게 보임. mipmap이 왜 필요한지 직관적으로 보인다.

**실험 3: 분기 vs 균일 워프**

```wgsl
// A: 픽셀 좌표로 분기 (보통 8x8 단위로 균일)
@fragment
fn fsA(in: VOut, @builtin(position) p: vec4f) -> @location(0) vec4f {
  let block = u32(p.x) / 8u;
  if ((block & 1u) == 0u) { return cheapColor(); }
  else { return expensiveColor(); }
}

// B: 무작위 noise로 분기 (워프 내에서 갈림)
@fragment
fn fsB(in: VOut) -> @location(0) vec4f {
  if (rand(in.uv) > 0.5) { return cheapColor(); }
  else { return expensiveColor(); }
}
```

B가 훨씬 느림 (워프 다이버전스).

Spector.js나 Chrome WebGPU 캡처로 한 드로 콜에서 프래그먼트 셰이더가 몇 번 호출됐는지 확인 가능.

## ⚡ 성능 임팩트

프래그먼트 셰이더는 거의 모든 GPU 워크로드의 핵심 비용.

**주요 비용 요인**:

1. **픽셀 수**: 해상도 ↑ → 비용 선형 증가.
2. **오버드로**: 같은 픽셀 N번 그리면 N배.
3. **셰이더 명령 수**: 산술 연산은 사이클 단위로 추가.
4. **텍스처 샘플링 수**: 각 샘플당 수십~수백 사이클.
5. **워프 다이버전스**: 분기로 인한 효율 손실.

**UI 프레임워크에서의 실제 비용**:

- 단순 배경 색 그리기: ~5 cycles/pixel
- 단순 텍스처 그리기: ~20 cycles/pixel
- 둥근 모서리 SDF: ~30 cycles/pixel
- Drop shadow (Gaussian blur): ~200+ cycles/pixel
- BackdropFilter (frosted glass): ~500+ cycles/pixel

그래서 "왜 backdrop blur가 UI를 느리게 만드는가"의 답은 명확하다. 200만 픽셀 × 500 cycles = 10억 cycles. 모바일 GPU는 이걸 16ms 안에 못 끝낸다.

## 🤔 트레이드오프

**계산 vs 텍스처 lookup**: 복잡한 함수를 셰이더에서 계산 vs 미리 계산해 텍스처로. 캐시 친화적이면 텍스처가 빠르고, 임의 접근이면 계산이 빠름.

**셰이더 단일화 vs 다양화**: 셰이더 종류가 많으면 파이프라인 전환 비용. 하나로 통합하면 분기가 늘어 일부 픽셀에 불필요한 계산.

**Forward vs Deferred 렌더링**: Forward는 셰이더에서 모든 라이팅. Deferred는 G-buffer 만들고 라이팅 패스 분리. UI는 Forward가 표준.

## 📌 핵심 정리

1. 프래그먼트 셰이더는 픽셀당 실행되며 거의 항상 GPU의 병목.
2. 텍스처 샘플링이 가장 비싸고 캐시 친화도가 핵심.
3. 2×2 quad 단위 실행 → derivative와 워프 다이버전스의 원인.
4. `discard`와 깊이 출력은 early-Z를 깨뜨려 성능 저하.
5. UI의 backdrop filter/blur/shadow는 프래그먼트 셰이더 비용이 압도적.

## 🤔 생각해볼 문제

- iOS의 frosted glass(backdrop blur)가 항상 부드럽게 60fps로 도는 이유는 무엇일까? Apple GPU의 어떤 특성이 이를 가능하게 하고, 같은 효과를 Android에서 구현하면 왜 종종 느릴까?
- 동적 분기 안에서 텍스처를 샘플링할 때 LOD가 잘못 계산되는 문제를 어떻게 회피할 수 있나? `textureSampleGrad`나 `textureSampleLevel`이 이를 어떻게 해결하는가?
- 같은 픽셀을 5번 그리는 UI(deep overdraw)와 한 번 그리는 UI 중, 둘 다 같은 셰이더라면 비용 차이는 정확히 몇 배일까? 만약 셰이더가 단순 단색 그리기라면? backdrop blur라면?

---

<div align="center">

[← 이전: 래스터화](./04-rasterization.md) | [🏠 홈](../README.md) | [다음: 출력 병합 →](./06-output-merger.md)

</div>
