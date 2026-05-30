# Chapter 3.3. 텍스처 샘플링 — UV·필터링·mipmap

> **🎯 핵심 질문**: 텍스처에서 한 픽셀의 색을 읽어오는 일이 왜 셰이더에서 가장 비싼 연산 중 하나이며, mipmap·bilinear·anisotropic이 각각 무엇을 사들이고 무엇을 지불하는가?

## 🔍 왜 이게 존재하는가

3D 모델에 격자 무늬가 있다고 하자. 격자선을 정점 한 줄마다 만들면 정점 수가 폭발한다. 대신 모델 표면에 사진 한 장을 "붙이는" 게 텍스처(texture)다. 사진의 어느 픽셀이 모델의 어디에 가는지를 정점마다 `(u, v)` 좌표로 표시하고, 래스터라이저가 그 사이를 보간한다.

UI도 똑같다. PNG 이미지를 화면에 그리는 건 사실상 "사각형 두 개에 텍스처를 붙이는 것"이고, 둥근 모서리도 보통 SDF(Signed Distance Field) 텍스처를 샘플링한다. 폰트 글리프도 아틀라스 텍스처. **현대 UI 렌더링의 대부분은 텍스처 샘플링이다.**

문제는 정점은 수십~수만 개여도 텍스처를 읽는 일은 **픽셀마다** 발생한다는 것. 1080p 풀스크린에서 픽셀당 텍스처를 한 번 읽으면 프레임당 200만 번의 메모리 접근이다. GPU 캐시와 샘플링 하드웨어가 이 트래픽을 어떻게 다루는지 알지 못하면 60fps가 무너지는 원인을 찾을 수 없다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1. "텍스처는 그냥 픽셀 배열"**
물리적으로는 맞지만, GPU에서는 **샘플링 하드웨어**가 따로 있다. `texture(sampler, uv)` 한 줄은 실제로는 (1) uv → 정수 텍셀 좌표 변환, (2) 4개(또는 8개) 텍셀 fetch, (3) bilinear weighting, (4) mipmap 두 레벨 trilinear 블렌딩까지 포함한다. CPU에서 배열 인덱싱과는 완전히 다른 연산이다.

**오해 2. "큰 텍스처는 그냥 메모리만 더 먹는다"**
아니다. **대역폭**을 더 먹는다. 화면에 작게 표시되는 4K 텍스처는 멀리 떨어진 인접 텍셀들이 같은 픽셀에 매핑되면서 캐시 라인이 미스를 폭발시킨다. mipmap이 없으면 GPU는 4096×4096 안에서 띄엄띄엄 점프하고, 텍스처 캐시는 무용지물이 된다.

**오해 3. "Linear 필터링이 Nearest보다 4배 느리다"**
샘플링 하드웨어가 bilinear를 거의 공짜로 한다. 보통 1.1~1.5배 정도. 진짜 비싼 건 **anisotropic** (4x, 8x, 16x).

**오해 4. "Mipmap은 메모리 낭비"**
mipmap은 메모리를 **33%** 더 쓰지만 (1 + 1/4 + 1/16 + ... ≒ 4/3), 멀리서 보이는 텍스처의 캐시 hit rate를 극적으로 올린다. 메모리를 사고 대역폭을 번다.

**오해 5. "UV는 그냥 0~1 사이 숫자"**
UV 보간이 **perspective-correct** 보간을 한다는 점이 중요하다. 그렇지 않으면 멀리 있는 표면의 텍스처가 일그러진다. WGSL은 자동으로 해주지만 직접 보간하면 깨진다.

## ✨ 올바른 이해와 사용

기본 텍스처 샘플링 (WGSL):

```wgsl
@group(0) @binding(0) var my_texture: texture_2d<f32>;
@group(0) @binding(1) var my_sampler: sampler;

@fragment
fn fs_main(@location(0) uv: vec2<f32>) -> @location(0) vec4<f32> {
  // 이 한 줄이 텍스처 캐시 fetch + bilinear + mipmap LOD까지 다 함
  return textureSample(my_texture, my_sampler, uv);
}
```

GLSL이라면:

```glsl
uniform sampler2D u_texture;
in vec2 v_uv;
out vec4 fragColor;
void main() {
  fragColor = texture(u_texture, v_uv);
}
```

**UV 좌표 규약** (이미지 좌상단을 (0,0)이라 가정 시):

```
(0,0) ┌──────────────────────┐ (1,0)
      │                      │
      │     텍스처 이미지     │
      │                      │
(0,1) └──────────────────────┘ (1,1)
```

좌상단/좌하단 어느 쪽이 (0,0)인지는 API마다 다르다. OpenGL은 좌하단, D3D/Metal/Vulkan은 좌상단. 이미지 라이브러리(stb_image 등)가 좌상단 기준이면 OpenGL에서 텍스처가 뒤집혀 보인다.

**필터링 모드**:

```
┌─────────────┬──────────────────────────────────────────────────┐
│ Nearest     │ 가장 가까운 텍셀 하나만 fetch. 픽셀아트, 정수 배율.    │
│ Bilinear    │ 인접 4 텍셀 가중평균. 거의 표준.                    │
│ Trilinear   │ 인접 2 mipmap 레벨의 bilinear를 또 블렌딩.           │
│ Anisotropic │ 시야 각도에 따라 텍셀 수십 개를 비균등 sampling.      │
└─────────────┴──────────────────────────────────────────────────┘
```

**LOD(Level of Detail) 선택 공식**:

```
ρ = max(√((du/dx)² + (dv/dx)²) · w_tex,
        √((du/dy)² + (dv/dy)²) · h_tex)

LOD = log₂(ρ)
```

`du/dx, dv/dx`는 인접 픽셀로 갈 때 UV가 얼마나 변하는지 — 화면에서 1픽셀 이동했을 때 텍스처에서 몇 텍셀을 건너뛰는지를 본다. 한 픽셀이 텍셀 하나를 덮으면 LOD=0(원본), 두 텍셀이면 LOD=1(절반 크기 mipmap), 네 텍셀이면 LOD=2, 식으로.

## 🔬 내부 동작 원리

**mipmap 피라미드**:

```
Level 0   ┌─────────────────┐  1024×1024 (원본)
          │                 │
          │                 │
          └─────────────────┘
Level 1   ┌────────┐  512×512
          │        │
          └────────┘
Level 2   ┌────┐  256×256
          │    │
          └────┘
Level 3   ┌──┐  128×128
          └──┘
...
Level 10  ▪  1×1
```

각 레벨은 위 레벨의 2×2 블록을 평균(box filter) 또는 더 정교한 필터로 줄인 것이다. GPU는 빌드 시 또는 업로드 시 만든다.

**Bilinear의 내부 (한 mipmap 레벨에서)**:

```
UV (u, v) 가 텍셀 정수 격자 사이에 위치할 때:

       u₀ ────── u₁
   v₀  ┌──┬──┐
       │A │B │   가중치:
   v₁  ├──┼──┤    w_AB = (u - u₀), w_CD = (1 - w_AB)
       │C │D │    w_y  = (v - v₀)
       └──┴──┘
       
   최종 = (1-w_y)·((1-w_AB)·A + w_AB·B) + w_y·((1-w_AB)·C + w_AB·D)
```

샘플링 하드웨어는 4개 텍셀 fetch + 가중평균을 1 cycle (또는 그 근처) 안에 한다. 그래서 "bilinear는 거의 공짜"가 성립한다.

**Trilinear**는 인접한 두 mipmap 레벨에서 각각 bilinear를 한 후, LOD의 소수부로 또 블렌딩한다. **8 텍셀 fetch + 두 번의 가중평균**. 보통 bilinear의 2배 비용이지만 mipmap 간 갑작스러운 디테일 변화(LOD popping)를 없앤다.

**Anisotropic**: 표면이 카메라에 비스듬할 때(예: 멀리 뻗은 도로) UV 미분이 한 방향으로만 큼. bilinear는 정사각형 영역만 평균해서 흐릿해진다. anisotropic은 **긴 방향으로 여러 샘플**을 찍어 평균. 16x면 텍셀 fetch가 64개 이상 — bilinear의 16배 비용.

```
픽셀 footprint가 텍스처에서 길쭉한 타원일 때:

  bilinear (LOD=2 정사각 영역만 보고 평균 → 흐릿함):
       ┌────────┐
       │ 평균   │
       └────────┘

  anisotropic (긴 방향으로 여러 샘플):
       ┌─┬─┬─┬─┬─┬─┐
       │S│S│S│S│S│S│  ← 평균 → 선명함
       └─┴─┴─┴─┴─┴─┘
```

**텍스처 캐시 동작**:

GPU는 텍스처를 **swizzled** (Z-order/Morton order) 또는 tiled 레이아웃으로 저장한다. 화면에서 인접한 픽셀이 텍스처에서도 인접한 텍셀을 읽도록. mipmap이 있으면 캐시 라인 한 줄이 더 많은 픽셀을 cover. 없으면 한 캐시 라인이 한 픽셀에만 유효 → DRAM 트래픽 폭증.

## 💻 실험으로 확인하기

**실험 1. UV를 색으로 시각화**

```wgsl
@fragment
fn fs_main(@location(0) uv: vec2<f32>) -> @location(0) vec4<f32> {
  return vec4<f32>(uv, 0.0, 1.0);  // R=u, G=v
}
```

왼쪽 아래가 검정, 오른쪽 위가 노랑이면 UV가 정상. 텍스처가 뒤집혀 보이면 V를 `1.0 - v`로 뒤집어 확인.

**실험 2. mipmap LOD 시각화**

```wgsl
// WGSL은 textureSampleLevel로 명시적 LOD를 줄 수 있음
let lod = textureNumLevels(my_texture);
return textureSampleLevel(my_texture, my_sampler, uv, f32(forced_lod));
```

`forced_lod`를 0,1,2,3으로 바꾸며 화면을 비교해보면 mipmap 한 레벨이 얼마나 흐려지는지 보인다.

**실험 3. Anisotropic on/off 비교**

WebGPU에서 sampler 생성 시 `maxAnisotropy: 1` 과 `maxAnisotropy: 16` 을 비교. 카메라에 비스듬한 표면(바닥 plane)에서 차이가 가장 크다. 60fps에서 1fps 떨어지면 GPU 텍스처 유닛이 병목임을 의미.

**실험 4. mipmap 끄고 멀리서 텍스처 보기**

mipmap 비활성 + 멀리서 보면 "moire" 패턴(aliasing)이 보인다. 작은 화면 픽셀이 큰 텍셀 간격을 건너뛰며 sampling하기 때문. mipmap을 켜면 사라진다 — 사실 mipmap은 메모리 절약보다는 **aliasing 방지**가 핵심이다.

**실험 5. 텍스처 대역폭 측정**

GPU profiler(RenderDoc, Xcode GPU Capture, Spector.js)에서 "Texture Read Bandwidth" 또는 "L2 Cache Miss"를 본다. 같은 장면을 mipmap on/off로 비교하면 off일 때 대역폭이 수 배가 된다.

## ⚡ 성능 임팩트

| 작업 | 텍셀 fetch | 상대 비용 |
|---|---|---|
| `textureLoad` (캐시 적중) | 1 | 1× |
| Nearest | 1 | 1× |
| Bilinear | 4 | 1.0~1.2× |
| Trilinear | 8 | 1.5~2× |
| Anisotropic 4x | ~16 | 4× |
| Anisotropic 16x | ~64 | 8~16× |
| mipmap 없는 원거리 sample | 캐시 미스 폭발 | 매우 비쌈 |

**"한 줄이 200만 번"**: 1080p 풀스크린 fragment 셰이더에서 `textureSample` 두 번이면 60fps 기준 초당 약 **2.4억 회의 텍스처 fetch**다. 모바일 GPU의 텍스처 유닛은 보통 SM당 4개라 이 트래픽이 ALU 비용을 압도한다. UI에서 background와 overlay 이미지를 둘 다 풀스크린으로 깔면 텍스처 유닛이 헐떡인다.

**Skia/Impeller 사례**:
- Skia는 이미지를 GPU 텍스처로 올리고 atlas에 packing한다. 작은 아이콘 100개도 한 텍스처 안에 모아두면 bind 비용을 줄인다.
- Impeller는 mipmap을 적극적으로 사용한다. 스크롤 중 이미지가 줄어들 때 mipmap 없으면 즉시 aliasing.
- Compose의 `BitmapPainter`는 기본으로 bilinear. picture의 `FilterQuality.HIGH`는 trilinear + mipmap을 활성화.

**UI에서의 함정**: 둥근 모서리 + 그림자 + blur를 한 번에 적용하면 텍스처 read가 여러 패스에 걸쳐 누적된다. blur는 보통 9~25 tap을 두 번(가로/세로)이라 한 픽셀당 텍스처 fetch가 18~50회.

## 🤔 트레이드오프

- **Nearest vs Linear**: Nearest는 픽셀아트와 정수 스케일에 적합, Linear는 자연스러운 보간이지만 픽셀 경계가 흐려짐.
- **Mipmap 메모리(+33%) vs 대역폭/aliasing**: 메모리가 빠듯한 임베디드 환경 외에는 거의 항상 켜는 게 옳다.
- **Anisotropic 품질 vs 비용**: 16x는 비스듬한 표면에 압도적이지만 16배 비용. 모바일에서는 보통 4x로 타협.
- **텍스처 해상도**: 너무 작으면 가까이서 흐림, 너무 크면 멀리서 대역폭 낭비(+mipmap 미사용 시 캐시 미스). 화면에 표시될 최대 크기에 맞추는 게 정석.
- **Atlas로 묶기 vs 분리하기**: 묶으면 bind 줄어들지만 mipmap이 어색해지거나(경계 누수, bleeding) 메모리 관리가 까다로워짐.
- **압축 텍스처(BCn/ASTC/ETC)**: 메모리/대역폭을 4~8배 절약하지만 압축 아티팩트가 있고 일부 컬러 데이터에는 부적합.

## 📌 핵심 정리

1. 텍스처 샘플링은 셰이더에서 가장 비싼 연산 중 하나다. **메모리 fetch + 하드웨어 필터링** 이 결합되어 있고, 픽셀당 발생하므로 양이 엄청나다.
2. UV는 0~1 정규화 좌표이며, 보간은 **perspective-correct**로 GPU가 처리한다. 직접 보간하면 깨진다.
3. Bilinear는 하드웨어 가속으로 거의 공짜, Trilinear는 2배, Anisotropic 16x는 8~16배. 비용은 텍셀 fetch 수에 비례한다.
4. Mipmap은 LOD = log₂(ρ) 공식으로 자동 선택된다. 메모리 33%를 사고 **대역폭과 anti-aliasing**을 번다. 끄면 멀리서 moire와 캐시 미스가 폭발.
5. UI에서도 이미지·아이콘·폰트·blur가 모두 텍스처 fetch다. 한 화면에 깔리는 텍스처 read 총량을 의식해야 60fps가 유지된다.

## 🤔 생각해볼 문제

1. 폰트 글리프를 SDF(Signed Distance Field) 텍스처로 그리면 어떤 mipmap 동작이 일어나며, 일반 bitmap 폰트와 비교해 어느 LOD에서 더 깔끔한가?
2. `blur`를 9-tap Gaussian으로 가로/세로 두 번 한다면 한 픽셀당 텍스처 fetch는 몇 번인가? 같은 결과를 더 적은 fetch로 내는 트릭은? (힌트: linear sampler의 가중 평균을 활용)
3. Atlas에 packing된 아이콘이 mipmap을 켰을 때 경계가 옆 아이콘 색으로 번지는 현상은 왜 생기며, 어떻게 해결하는가?

---

<div align="center">

[← 이전: 좌표계와 변환](./02-coordinate-systems-mvp.md) | [🏠 홈](../README.md) | [다음: 라이팅 기초 →](./04-lighting-basics.md)

</div>
