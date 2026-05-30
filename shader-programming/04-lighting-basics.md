# Chapter 3.4. 라이팅 기초 — Diffuse·Specular

> **🎯 핵심 질문**: 표면이 "빛난다"는 시각 효과를 만드는 Lambert·Blinn-Phong 수식은 무엇을 계산하며, 정점 라이팅과 프래그먼트 라이팅의 비용 차이는 왜 한 자리 수가 아닌가?

## 🔍 왜 이게 존재하는가

3D 모델이 단색으로 칠해지면 평면 도형으로 보인다. 입체감은 **표면이 받는 빛이 각도에 따라 달라진다**는 사실에서 온다. 우리 눈이 이걸 무의식적으로 처리한다. 그래서 GPU에서 형태감을 주려면, 표면의 노멀(normal)과 광원 방향의 관계로 색을 변조해야 한다.

라이팅은 단순한 미적 장식이 아니다. UI에서도 곳곳에 쓰인다.
- Material Design의 elevation: 카드 그림자는 사실상 ambient + soft shadow.
- iOS의 glass/translucency: 빛의 산란 근사.
- 3D 시각화 차트: Lambert만 적용해도 막대가 입체로 보임.
- 게임 UI: 버튼에 metallic·glossy 셰이딩.

핵심은 라이팅이 **픽셀마다 도는 코드**라는 점. 같은 dot product 한 줄이 1080p에서 초당 1.2억 번 실행된다. 라이팅을 vertex에서 할지 fragment에서 할지의 선택만으로 GPU 비용이 1000배 차이날 수 있다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1. "조명 모델은 사실적"**
Lambert와 Blinn-Phong은 사실적이지 않다. 1970년대에 만들어진 경험적(empirical) 근사다. 진짜 물리 기반 렌더링은 PBR(Cook-Torrance 등)이고, Disney BRDF 같은 더 복잡한 식이다. 그래도 Lambert는 여전히 모든 렌더러의 기초로 살아있다 — 가성비가 좋아서.

**오해 2. "Specular는 거울 반사"**
Blinn-Phong의 specular는 거울 반사가 아니라 **광택(highlight)** 이다. 거울처럼 환경을 비추려면 환경맵이나 reflection probe가 필요하다.

**오해 3. "Normal 벡터는 정점에 정의된 그대로 쓰면 된다"**
정점 셰이더에서 normal에 **Model 행렬**을 그대로 곱하면 비균일 스케일에서 normal이 휘어진다. Inverse-transpose를 곱해야 한다. 또 fragment에서 보간된 normal은 보통 단위벡터가 아니다 — `normalize()`를 다시 해야 한다.

**오해 4. "정점 라이팅으로 충분하다"**
정점 수가 적으면 면 가운데 highlight가 사라진다(Gouraud shading). 정점 사이를 색으로 보간하니까. 부드러운 표면일수록 fragment 라이팅이 필요하다.

**오해 5. "광원이 멀리 있어도 같은 식"**
점광원(point light)은 거리에 따른 감쇠(attenuation) 항이 들어가고, 방향광(directional light)은 들어가지 않는다. 식이 다르다.

## ✨ 올바른 이해와 사용

**Lambert (Diffuse) 수식**:

```
L_diffuse = max(N · L, 0) × C_albedo × C_light
```

- `N`: 표면 법선 (단위 벡터)
- `L`: 표면에서 광원으로 가는 방향 (단위 벡터)
- `C_albedo`: 표면 색
- `C_light`: 광원 색/세기

핵심 직관: 표면이 광원을 정면으로 보면 `N·L=1`(가장 밝음), 90도 비스듬하면 `N·L=0`(어두움), 반대편이면 음수(클램프).

**Blinn-Phong (Specular) 수식**:

```
H = normalize(L + V)              // V: 표면에서 카메라로 가는 방향
L_specular = max(N · H, 0)^s × C_light  // s = shininess (8 ~ 128)
```

`H`는 halfway vector — 광원과 시점의 중간 방향. 표면 법선이 H에 가까울수록 highlight가 강해진다. Blinn이 원래 Phong의 `reflect()` 대신 halfway를 쓴 건 약간 더 빠르고 결과도 자연스러워서.

**최종 색**:

```
color = ambient + L_diffuse + L_specular
```

`ambient`는 직접광이 아닌 환경에서 오는 빛 근사 (보통 0.1~0.2 × albedo).

**WGSL 구현 (fragment shader, 점광원, 픽셀당 라이팅)**:

```wgsl
struct Uniforms {
  light_pos:   vec3<f32>,
  light_color: vec3<f32>,
  camera_pos:  vec3<f32>,
  albedo:      vec3<f32>,
  shininess:   f32,
};
@group(0) @binding(0) var<uniform> u: Uniforms;

struct FSIn {
  @location(0) world_pos: vec3<f32>,
  @location(1) world_normal: vec3<f32>,
};

@fragment
fn fs_main(in: FSIn) -> @location(0) vec4<f32> {
  // 매 픽셀: ~200만 번/프레임 × 60fps = 1.2억 번/초
  let N = normalize(in.world_normal);
  let L = normalize(u.light_pos - in.world_pos);
  let V = normalize(u.camera_pos - in.world_pos);
  let H = normalize(L + V);

  let ndotl = max(dot(N, L), 0.0);
  let ndoth = max(dot(N, H), 0.0);

  let diffuse  = ndotl * u.albedo;
  let specular = pow(ndoth, u.shininess) * vec3<f32>(1.0);  // 흰 highlight
  let ambient  = 0.1 * u.albedo;

  return vec4<f32>((ambient + diffuse + specular) * u.light_color, 1.0);
}
```

GLSL 정점 라이팅(Gouraud)으로 같은 효과 — 정점 셰이더에서 계산하고 색을 보간:

```glsl
// vertex shader
out vec3 v_color;
void main() {
  vec3 world_pos = (u_model * vec4(a_pos, 1.0)).xyz;
  vec3 N = normalize(mat3(u_normal_matrix) * a_normal);
  vec3 L = normalize(u_light_pos - world_pos);
  float ndotl = max(dot(N, L), 0.0);
  v_color = ndotl * u_albedo;          // 색 자체를 보간
  gl_Position = u_mvp * vec4(a_pos, 1.0);
}
// fragment shader
in vec3 v_color;
void main() { fragColor = vec4(v_color, 1.0); }
```

정점 수가 fragment 수보다 100배 적으면 100배 싸지만, highlight가 정점 사이에 끼면 사라진다.

## 🔬 내부 동작 원리

**왜 `N · L`이 밝기인가** (Lambert의 코사인 법칙):

```
광원 →→→→  ▒▒▒▒▒▒▒▒  표면 (정면)
            ▒▒▒▒▒▒▒▒
            
표면이 정면이면 단위 면적에 들어오는 빛 = 1.0

광원 →→→→     ╲ 표면 (45도 기울임)
              ╲
              
같은 광선이 더 넓은 표면적에 퍼짐 → 단위면적당 밝기 ↓
밝기 비율 = cos(θ) = N · L
```

빛이 단위 면적당 얼마나 들어오는지의 기하학적 비율이 곧 `cos θ`고, 그게 `N · L`이다.

**Normal 변환 함정**:

```
표면이 X축으로 2배 스케일됐다고 하자. Model 행렬:
M = ┌ 2 0 0 0 ┐
    │ 0 1 0 0 │
    │ 0 0 1 0 │
    │ 0 0 0 1 │

원래 normal (1, 1, 0)을 그냥 M으로 변환하면 (2, 1, 0).
하지만 이건 표면 평면에 더 이상 수직이 아니다! 잘못된 답.

올바른 변환: transpose(inverse(mat3(M)))
이걸 inverse-transpose 또는 "normal matrix"라 부른다.
```

**보간된 Normal**:

정점 셰이더에서 (1,0,0)과 (0,1,0)을 출력하면 fragment에서 보간된 값이 (0.5, 0.5, 0) — 길이가 √0.5 ≒ 0.707이다. dot product가 작아져 어두워진다. 그래서 fragment 셰이더의 첫 줄은 항상 `normalize(in.normal)`.

**Phong vs Blinn-Phong**:

```
Phong:     R = 2(N·L)N - L,  spec = (R · V)^s
Blinn:     H = normalize(L + V),  spec = (N · H)^s
```

같은 shininess `s`에서 Blinn-Phong의 highlight가 좀 더 넓다 — 보통 Phong의 4배 `s`를 써야 비슷한 크기. 계산 비용은 Blinn이 약간 적다(reflect 대신 합 + 정규화).

**왜 fragment 라이팅이 압도적으로 비싼가**:

```
정점 라이팅:  vertex 수 × (normalize, dot, pow) ≒ 수천~수만 회 / 프레임
fragment 라이팅: pixel 수 × (normalize×4, dot×2, pow×1) ≒ 200만 × 7~8 ALU
              = 1500만 ALU op / 프레임 × 60fps = 9억 ALU op/s
```

같은 식인데 비용이 100~1000배 차이난다 — 픽셀 수가 정점 수보다 그만큼 많기 때문.

## 💻 실험으로 확인하기

**실험 1. N·L만 색으로 출력**

```wgsl
return vec4<f32>(vec3<f32>(max(dot(N, L), 0.0)), 1.0);
```

흑백 음영이 보인다. 광원을 향한 면이 흰색, 옆면이 회색, 뒷면이 검정. 입체감의 본질이 한 줄로 드러난다.

**실험 2. Normal을 색으로 시각화**

```wgsl
return vec4<f32>(N * 0.5 + 0.5, 1.0);
```

표면이 위로 향한 부분은 초록, 옆으로 향한 부분은 빨강/파랑. 노말 맵 디버깅의 정석.

**실험 3. Shininess 비교**

```wgsl
// s = 8, 32, 128을 각각 띄워 보면
let spec = pow(ndoth, 8.0);    // 넓은 highlight (플라스틱)
let spec = pow(ndoth, 32.0);   // 중간 (광택 페인트)
let spec = pow(ndoth, 128.0);  // 작고 강함 (금속/유리)
```

`s`가 클수록 highlight가 작고 날카로워진다. UI 버튼의 metallic 효과는 보통 `s ≒ 64~256`.

**실험 4. 정점 vs 픽셀 라이팅 한 화면 비교**

낮은 폴리곤(이코사헤드론, 20면체) 구체를 두 가지 방식으로 그린다. 정점 라이팅은 표면이 면처럼 보이고, 픽셀 라이팅은 부드럽다. fps 차이도 측정 — 단순 모델에선 거의 같지만 풀스크린 평면을 같은 셰이더로 채우면 fragment 라이팅이 압도적으로 비싸진다.

**실험 5. pow를 exp로 바꿔보기**

```wgsl
// pow(x, s) ≒ exp(s * log(x))
// 모바일 GPU에서 pow는 transcendental, 비쌈.
// 1차 근사: spec ≒ ndoth * ndoth * ndoth * ... (정수 곱)
let n2 = ndoth * ndoth;
let n4 = n2 * n2;
let n8 = n4 * n4;  // s=8 근사
```

`pow` 한 번 vs `mul` 세 번. 모바일에서 차이가 크다.

## ⚡ 성능 임팩트

| 라이팅 방식 | 정점 N개 / 픽셀 P개 / 광원 1개 기준 비용 |
|---|---|
| 정점 라이팅 (Gouraud) | ~10 ALU × N 정점 |
| 픽셀 라이팅 (Phong) | ~15 ALU × P 픽셀 |
| 광원 K개 | 위 비용 × K |
| 그림자 추가 | shadow map sample × K (텍스처 fetch도 추가) |
| Normal map 추가 | tangent space 변환 + texture fetch |

**"한 줄이 200만 번" 감각** — `pow(ndoth, 32)`를 fragment에 추가하면:

```
1920 × 1080 = 207만 픽셀
× 60fps    = 1.24억 회/s
× pow는 ALU 4~10 cycle (transcendental 유닛)
= 5~12 GFLOPS 의 비용
```

모바일 GPU(Mali-G77급)가 전체 ~1 TFLOPS인데, `pow` 한 줄로 0.5~1.2% 소모. 광원 4개에 모두 적용하면 5%. 이게 라이팅 한 줄의 무게다.

**UI 프레임워크 연결**:
- Skia의 `SkRuntimeEffect` (SkSL)로 사용자가 셰이더를 직접 짤 수 있다. iOS 위젯에서 metallic 효과 짤 때 Blinn-Phong이 그대로 들어감.
- Material 3의 "elevation" 그림자는 라이팅이 아니라 사전 계산된 blur. 실시간 라이팅이 너무 비싸서.
- Compose의 `Modifier.shadow()`는 shadow caster가 아니라 9-patch 텍스처 + blur 조합.
- Three.js의 `MeshPhongMaterial`이 정확히 Blinn-Phong을 fragment에 구현.

## 🤔 트레이드오프

- **Vertex vs Fragment 라이팅**: Vertex는 싸지만 highlight 분실/면 부각. Fragment는 부드럽지만 100~1000배 비쌈. 폴리곤이 많은 모델은 vertex로도 충분.
- **Phong vs Blinn-Phong**: Blinn은 약간 빠르고 약간 넓은 highlight. 실용적으론 호환 가능.
- **점광원 vs 방향광**: 점광원은 거리 감쇠 계산이 추가, 방향광은 단순. 무한히 먼 광원(태양)은 방향광.
- **`pow` 사용 vs 다항식 근사**: `pow`는 정확하지만 transcendental. 모바일에선 `(N·H)²ⁿ` 형태로 정수 곱 근사가 자주 쓰임.
- **per-pixel normalize vs vertex에서 한 번**: per-pixel은 항상 정확, vertex는 보간 후 normalize 안 하면 길이 오차로 어두워짐.
- **다중 광원**: 광원당 비용이 누적. forward rendering은 광원이 늘수록 픽셀 셰이더가 무거워지고, deferred rendering은 G-buffer로 분리해 광원 수를 줄임.

## 📌 핵심 정리

1. Lambert 디퓨즈 `max(N·L, 0)`은 코사인 법칙의 직접 구현 — 표면이 광원을 정면으로 볼수록 단위면적당 빛이 많다.
2. Blinn-Phong specular `(N·H)^s`는 광원과 시점의 halfway 방향과 노말의 정렬도로 highlight 강도를 만든다. `s`가 클수록 좁고 날카로움.
3. Normal은 inverse-transpose 행렬로 변환해야 비균일 스케일에서도 유효하다. Fragment 보간 후엔 반드시 `normalize`.
4. 같은 라이팅 식이 vertex에 있느냐 fragment에 있느냐로 비용이 100~1000배 차이난다. 픽셀 수와 정점 수의 격차 때문.
5. `pow` 한 줄이 픽셀마다 도는 비용은 1080p 60fps에서 수 GFLOPS다. UI/모바일에서는 다항식 근사나 사전 계산 그림자로 우회한다.

## 🤔 생각해볼 문제

1. Material Design의 elevation 그림자는 왜 실시간 라이팅으로 안 하고 사전 계산된 blur 텍스처로 처리할까? 정확히 어떤 비용을 회피하고 있는가?
2. 모바일 GPU에서 `pow(x, 8)` 대신 `x*x*x*x*x*x*x*x` 또는 `((x*x)*(x*x))*((x*x)*(x*x))`로 바꾸면 어느 쪽이 빠르며, 컴파일러가 이걸 자동으로 해주리라 기대해도 되는가?
3. 정점 N개 모델에서 vertex 라이팅과 fragment 라이팅의 비용이 같아지는 화면 픽셀 수를 식으로 표현해보자. 그 식이 어느 N에서 fragment 쪽이 항상 비싸지는지 알려주는가?

---

<div align="center">

[← 이전: 텍스처 샘플링](./03-texture-sampling.md) | [🏠 홈](../README.md) | [다음: 셰이더 디버깅 →](./05-shader-debugging.md)

</div>
