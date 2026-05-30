# Chapter 2.2. 정점 셰이더 — 좌표 변환

> **🎯 핵심 질문**: 3D 모델의 정점(vertex) 하나가 어떻게 화면 위 한 점이 되는가? 모델·뷰·투영(MVP) 행렬 곱셈은 왜 4×4여야 하는가? 그리고 정점 셰이더는 왜 "정점당 병렬"이 가능한가?

## 🔍 왜 이게 존재하는가

정점 셰이더(vertex shader)의 역할은 단순하다: **정점 하나를 입력받아 정점 하나를 출력**한다. 입력은 모델 공간(model space)의 위치, UV, 노멀(normal) 등. 출력은 적어도 클립 공간(clip space)의 `vec4` 좌표와, 그 뒤 단계로 보낼 보조 데이터.

왜 이 단계가 필요한가? 우리가 화면에 그리고 싶은 건 보통 **로컬 좌표계**로 정의된 모델이다. 큐브의 정점은 보통 `(-1, -1, -1)`부터 `(1, 1, 1)`까지로 정의돼 있다. 하지만 화면에는 그 큐브가 카메라로부터 5m 떨어져 있고, 45도 회전되어 있으며, 원근감(perspective)이 적용된 모습으로 나타나야 한다. 이 변환을 정점마다 적용해야 한다.

UI 프레임워크 관점에서도 마찬가지다. Compose의 `Modifier.offset(x = 100.dp, y = 200.dp)`는 결국 정점 셰이더에서 행렬 곱셈으로 변환된다. Flutter의 `Transform.rotate(angle: π/4)`도 같다. CSS의 `transform: translate(100px, 50px) rotate(45deg)`도 마찬가지. **모든 2D/3D 변환은 정점 셰이더에서 일어난다.** 컴포넌트 트리의 transform이 깊이 쌓여도, 결국 한 정점에 행렬 하나가 곱해지는 일이다.

또 하나 중요한 이유: 정점은 비교적 적다(픽셀에 비해). 그래서 정점 단계에서 한 번 계산해두면 다음 단계에서 보간(interpolation)으로 재활용할 수 있다. 픽셀마다 행렬 곱셈을 다시 하는 건 낭비다. 이 분담이 파이프라인의 본질이다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "정점 셰이더는 3D 게임에서나 쓴다."** UI도 화면 좌표로 변환하려면 정점 셰이더가 필요하다. 단지 행렬이 단순할 뿐(보통 직교 투영 + 약간의 변환). WebGPU/Metal/Vulkan에서 사각형 하나라도 그리려면 정점 셰이더를 거친다.

**오해 2: "MVP는 그냥 행렬 3개를 곱한 것이다."** 사실 더 깊다. MVP가 **4×4**인 이유는 단순 회전/스케일뿐 아니라 **이동(translation)과 원근 분할(perspective division)을 행렬 한 번으로 표현**하기 위함이다. 3×3으로는 이동이 표현 안 된다. 동차좌표(homogeneous coordinates)라는 트릭이 필수다.

**오해 3: "정점 셰이더에서 픽셀 색을 계산해도 된다."** 가능은 하지만 잘못된 곳. 정점 셰이더는 **정점당 한 번** 실행되고, 출력은 다음 단계에서 **보간**된다. 색을 정점에서 계산하면 정점 사이는 선형 보간된다. 정점이 3개뿐인 삼각형에서 그러면 그 보간이 거칠게 보인다. 색 계산은 프래그먼트 셰이더에서.

**오해 4: "정점 셰이더 안에서 다른 정점의 정보를 볼 수 있다."** 못 본다. 정점 셰이더는 **각 정점이 서로 독립적**이라는 가정 아래 병렬 실행된다. 옆 정점이 어디 있는지 알고 싶으면 다른 단계(geometry shader, tessellation, compute shader)를 써야 한다. 이 독립성이 바로 정점 셰이더가 수만 개의 코어에서 동시에 돌 수 있는 이유다.

**오해 5: "MVP 행렬을 정점 셰이더에서 매번 곱하는 게 비효율적이지 않나?"** 안 비효율적이다. CPU에서 미리 곱해서 하나의 행렬로 만들어 보내는 게 보통이다. 단, 모델별로 다르다면 별도로 보낸다. uniform 버퍼에 행렬 하나 올려두고 모든 정점이 공유하는 게 표준 패턴.

## ✨ 올바른 이해와 사용

정점 셰이더의 정확한 멘탈 모델은 이렇다.

```text
입력 (정점당 다름):           출력:
- position (vec3)             - @builtin(position) vec4  (필수)
- uv (vec2)                   - 보간될 속성들 (varying):
- normal (vec3)                 · UV, 색, 노멀, world position 등
- color (vec4)

입력 (모든 정점 공통):
- uniform: MVP, lights, time...
```

표준 WGSL 정점 셰이더:

```wgsl
struct VertexInput {
  @location(0) position: vec3f,
  @location(1) uv: vec2f,
};
struct VertexOutput {
  @builtin(position) clipPos: vec4f,
  @location(0) uv: vec2f,
};
struct Uniforms {
  mvp: mat4x4f,
};
@group(0) @binding(0) var<uniform> u: Uniforms;

@vertex
fn vs_main(in: VertexInput) -> VertexOutput {
  var out: VertexOutput;
  out.clipPos = u.mvp * vec4f(in.position, 1.0);
  out.uv = in.uv;
  return out;
}
```

GLSL 비교(같은 일을 함):

```glsl
#version 450
layout(location = 0) in vec3 position;
layout(location = 1) in vec2 uv;
layout(set = 0, binding = 0) uniform Uniforms { mat4 mvp; } u;
layout(location = 0) out vec2 vUv;
void main() {
  gl_Position = u.mvp * vec4(position, 1.0);
  vUv = uv;
}
```

핵심 패턴:
1. **입력은 정점 단위 attribute + 모든 정점 공유 uniform**.
2. **출력은 항상 clip space `vec4` + 보간 속성**.
3. **함수는 작고, 다른 정점에 의존하지 않는다**.

UI 프레임워크가 만드는 정점 셰이더는 대부분 이렇게 단순하다. Flutter의 Skia는 사각형 하나에 정점 4개를 만들어 직교 투영 행렬을 곱한다. Compose도 본질적으로 같다.

## 🔬 내부 동작 원리

### 동차좌표(Homogeneous Coordinates)와 4×4의 비밀

3D 점을 `(x, y, z, w)`의 4차원으로 표현하는 게 동차좌표다. 왜?

**문제**: 3×3 행렬은 회전·스케일·전단(shear)은 표현하지만 **이동(translation)은 못 한다**. 이동은 `p + t`인데, 행렬 곱은 선형 변환만 가능하다.

**해결**: 한 차원을 더해서 `w = 1`로 두면, 이동도 행렬 곱으로 표현된다.

```text
이동 행렬:
| 1 0 0 tx |   | x |   | x + tx |
| 0 1 0 ty | × | y | = | y + ty |
| 0 0 1 tz |   | z |   | z + tz |
| 0 0 0  1 |   | 1 |   |   1    |
```

회전·스케일·이동을 모두 같은 4×4로 표현할 수 있게 됐다. 그래서 여러 변환을 합성할 때 **행렬 곱셈만으로** 처리한다. `MVP = Projection × View × Model`이 의미하는 게 그거다.

### MVP의 의미

```text
[모델 공간]
   │ Model 행렬: 객체의 위치/회전을 월드에 배치
   ▼
[월드 공간 (World Space)]
   │ View 행렬: 카메라를 원점·축에 맞추는 변환
   ▼
[뷰 공간 (Camera/Eye Space)]
   │ Projection 행렬: 원근(perspective) 또는 직교(orthographic)
   ▼
[클립 공간 (Clip Space)]  ← 정점 셰이더 출력
   │ 원근 분할 (perspective division): xyz / w
   ▼
[NDC: Normalized Device Coords]  -1 ~ +1
   │ 뷰포트 변환
   ▼
[스크린 공간 (Screen Space)]  픽셀 좌표
```

UI는 보통 Model과 View가 단위행렬이고 Projection이 직교(orthographic)다. 그래서 `clipPos = ortho * vec4(screenPos, 0, 1)` 같은 단순 변환이면 충분하다.

### 원근 분할(Perspective Division)

투영 행렬이 만들어내는 출력 `(x, y, z, w)`에서 `w`는 보통 1이 아니다(원근의 경우 깊이의 함수). 정점 셰이더 다음 단계에서 자동으로 `(x/w, y/w, z/w)`를 계산한다. 이게 **멀리 있는 점일수록 화면 중앙으로 모이는** 원근 효과다.

```text
가까운 점:  (10, 5, -2, 2)   → x/w = 5    (화면 오른쪽)
먼 점:      (10, 5, -50, 50) → x/w = 0.2  (화면 중앙 근처)
```

같은 모델 좌표라도 카메라에서 멀면 화면 중앙으로 수렴한다.

### 정점당 병렬 실행

정점 셰이더는 입력 정점들끼리 서로 모른다. GPU는 32개(NVIDIA warp) 또는 64개(AMD wave) 정점을 한 묶음(SIMD)으로 처리한다. 모두 같은 코드, 다른 데이터.

```text
GPU 코어 32개 (1 warp):
  코어 0: vs_main(vertex[0])  ┐
  코어 1: vs_main(vertex[1])  │
  코어 2: vs_main(vertex[2])  ├─ 모두 동시 실행
  ...                          │
  코어 31: vs_main(vertex[31])┘
```

수만 개의 정점을 처리해도 워프 단위로 묶여 흘러간다. 그래서 정점 셰이더 안에 `if (vertex_id > 100) { ... heavy ... }` 같은 분기를 쓰면, 같은 워프 안에서 일부 코어가 heavy를 돌고 일부는 노는 **워프 다이버전스(warp divergence)**가 생긴다. 정점 셰이더는 분기를 최소화하는 게 좋다.

## 💻 실험으로 확인하기

회전하는 사각형을 만들어보자. MVP의 M(Model 회전)만 시간에 따라 바꾼다.

```javascript
const shader = `
struct Uniforms { mvp: mat4x4f };
@group(0) @binding(0) var<uniform> u: Uniforms;

struct VOut {
  @builtin(position) pos: vec4f,
  @location(0) color: vec3f,
};

@vertex
fn vs_main(@location(0) p: vec2f, @location(1) c: vec3f) -> VOut {
  var out: VOut;
  out.pos = u.mvp * vec4f(p, 0.0, 1.0);
  out.color = c;
  return out;
}
@fragment
fn fs_main(@location(0) c: vec3f) -> @location(0) vec4f {
  return vec4f(c, 1.0);
}
`;

// 정점: 사각형 (2 삼각형, 6 정점)
const verts = new Float32Array([
  -0.5,-0.5, 1,0,0,  0.5,-0.5, 0,1,0,  0.5,0.5, 0,0,1,
  -0.5,-0.5, 1,0,0,  0.5,0.5, 0,0,1,  -0.5,0.5, 1,1,0,
]);

// 매 프레임 MVP를 갱신
function frame(t) {
  const c = Math.cos(t/1000), s = Math.sin(t/1000);
  const mvp = new Float32Array([
     c, s, 0, 0,
    -s, c, 0, 0,
     0, 0, 1, 0,
     0, 0, 0, 1,
  ]);
  device.queue.writeBuffer(uniformBuf, 0, mvp);
  // ... draw ...
  requestAnimationFrame(frame);
}
```

이 코드는 정점 6개에 대해 정점 셰이더가 6번 실행된다(병렬). MVP를 바꾸면 사각형이 회전한다. **MVP는 한 번만 CPU에서 만들고, 정점 6개가 그걸 공유한다**는 점에 주목.

확장 실험: MVP를 정점 셰이더 안에서 `Projection * View * Model`로 곱해보고, CPU에서 미리 곱한 버전과 비교. 정점 수가 적을 땐 차이 없지만, 100만 개 정점이면 정점 셰이더가 100만 번 더 곱셈을 하게 된다.

Spector.js로 캡처하면 `gl_Position` 출력값이 각 정점마다 어떻게 다른지 볼 수 있다.

## ⚡ 성능 임팩트

정점 셰이더는 거의 항상 **싸다**. 정점이 10K~100K 정도면 모던 GPU는 0.1ms 안에 처리한다. 하지만 다음 경우엔 비싸진다.

- **정점 수가 폭발적으로 많을 때**: 고폴리(high-poly) 3D 모델, 또는 잘못 분할된 UI 메쉬(text glyph가 정점 수천 개로 만들어지는 경우).
- **셰이더 안에 비싼 연산**: 행렬 곱셈 여러 번, 스킨드 메쉬(skinning) 본 행렬 가져오기, 노멀 변환.
- **uniform 버퍼가 거대할 때**: 매 정점이 거대한 UBO를 읽으면 캐시 미스가 자주 난다.
- **속성(attribute)이 많을 때**: 정점당 64바이트가 넘어가면 메모리 대역폭이 병목.

UI 프레임워크 관점에서, Compose가 텍스트를 글리프 단위 메쉬로 만들 때 정점이 너무 잘게 쪼개지면 정점 셰이더 호출 수가 폭발한다. 그래서 텍스트 아틀라스(text atlas)로 한 번에 그리는 게 표준 최적화.

## 🤔 트레이드오프

**정점 셰이더 vs CPU 미리 계산**: CPU에서 미리 변환하면 정점 셰이더가 단순해지지만, CPU가 정점 수만큼 일을 한다. 정적 메쉬는 GPU에 한 번 올리고 정점 셰이더에서 매 프레임 변환하는 게 보통 더 빠르다. 동적 메쉬는 케이스 바이 케이스.

**Per-vertex vs Per-fragment 계산**: 라이팅이나 색 계산을 정점 셰이더에서 하면 빠르지만(정점 수가 적으므로), 보간으로 인해 정밀도가 떨어진다. 프래그먼트 셰이더에서 하면 정확하지만 비싸다. Gouraud vs Phong 셰이딩의 차이.

**유연성 vs 단순성**: 정점 셰이더에 분기와 동적 계산을 많이 넣으면 유연하지만, 워프 다이버전스로 성능이 떨어진다. UI 프레임워크들이 정점 셰이더를 매우 단순하게 유지하는 이유.

## 📌 핵심 정리

1. 정점 셰이더는 정점 1개 → 정점 1개. 출력은 반드시 clip space `vec4`.
2. MVP 4×4 행렬은 동차좌표 덕분에 회전·스케일·이동·투영을 통합 표현.
3. 원근 분할은 정점 셰이더 다음 단계에서 자동으로 `xyz / w`.
4. 정점들끼리 서로 모름 → 정점당 완전 병렬 실행.
5. UI에서도 모든 transform은 정점 셰이더의 MVP에 들어간다.

## 🤔 생각해볼 문제

- 만약 `w = 0`인 정점을 출력하면 무슨 일이 일어날까? 그건 점이 아니라 **방향**(direction)을 의미한다. 어떻게 활용할 수 있을까? (힌트: skybox, directional light)
- SwiftUI의 `.rotation3DEffect(angle, axis)`는 내부적으로 정점 셰이더의 MVP에 어떻게 반영될까? 회전 행렬을 어떻게 구성할까?
- 정점 셰이더 안에서 다른 정점의 값에 접근해야 한다면(예: 메쉬 디포메이션) 어떻게 해야 할까? 왜 그게 정점 셰이더의 원칙을 깨뜨리는가, 그리고 compute shader가 어떻게 그 문제를 푸는가?

---

<div align="center">

[← 이전: 파이프라인 전체 조망](./01-pipeline-overview.md) | [🏠 홈](../README.md) | [다음: 프리미티브 조립과 클리핑 →](./03-primitive-assembly-clipping.md)

</div>
