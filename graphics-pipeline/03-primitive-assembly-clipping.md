# Chapter 2.3. 프리미티브 조립과 클리핑

> **🎯 핵심 질문**: 정점 셰이더가 뱉어낸 정점들이 어떻게 "삼각형"이 되는가? 화면 밖에 있는 삼각형은 어떻게 잘리고, 뒤를 보고 있는 삼각형은 왜 안 그려지는가? 그리고 winding order는 무엇이며, 그게 잘못되면 왜 모델이 사라지는가?

## 🔍 왜 이게 존재하는가

정점 셰이더는 정점 하나를 처리하지만, 우리가 그리고 싶은 건 **면(face)**이다. 그래서 정점들이 어떻게 묶여 도형(primitive)을 이루는지 결정하는 단계가 필요하다. 이게 **프리미티브 조립(primitive assembly)**이다.

GPU가 지원하는 프리미티브는 사실상 셋뿐이다: **점(point)**, **선(line)**, **삼각형(triangle)**. 사각형도, 오각형도 없다. 모든 형태는 삼각형으로 분해된다. 왜? 삼각형은 (1) 항상 평면이고, (2) 무게중심 좌표(barycentric coordinates)로 보간이 잘 정의되며, (3) 채워진 영역 판정이 단순(세 변의 부호 검사)하기 때문. 사각형은 비틀리면 평면이 아니라 보간이 깨진다.

조립 직후엔 두 가지 정리가 필요하다.

1. **클리핑(clipping)**: 화면 밖으로 삐져나간 부분 잘라내기. 잘못 처리하면 화면 밖에서도 셰이더가 돌아 자원 낭비.
2. **컬링(culling)**: 카메라 반대편을 보고 있는 면 버리기. 큐브는 카메라에서 보이는 면이 3개뿐인데, 6면을 다 그리면 절반은 헛수고.

UI 프레임워크 관점에서도 이 단계가 작동한다. Compose가 만든 UI 사각형은 결국 2개의 삼각형으로 조립된다. 화면 밖 스크롤 영역의 카드는 클리핑으로 잘리고, 사라진다(또는 사실은 그 전에 CPU에서 culling되지만, GPU도 한 번 더 한다).

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "GPU는 사각형도 그릴 수 있다."** 못 그린다. WebGPU/Vulkan/Metal 모두 `triangle-list`, `triangle-strip`, `line-list`, `line-strip`, `point-list` 정도다. `quad`는 없다. 사각형은 항상 삼각형 2개로.

**오해 2: "정점 순서는 상관없다."** 매우 상관있다. 삼각형은 정점 3개의 **순서(winding order)**가 시계방향(CW)이냐 반시계방향(CCW)이냐로 앞뒤가 결정된다. 후면 컬링(back-face culling)이 켜져 있고 winding이 반대면, 삼각형이 통째로 사라진다. "왜 안 보이지?" 의 매우 흔한 원인.

**오해 3: "클리핑은 화면 영역만 자른다."** 더 일반화돼 있다. 클립 공간에서 6개의 면(6-plane frustum: 위/아래/왼/오/근/원)으로 잘린다. 근평면(near plane)에 걸쳐 있는 삼각형이 잘리면 새 정점이 만들어진다. 이게 Sutherland–Hodgman 알고리즘의 일.

**오해 4: "후면 컬링은 항상 켜는 게 좋다."** UI는 보통 후면 컬링을 켜지 않거나, 모든 면을 앞면으로 만든다. 사각형 하나의 양면을 봐야 할 수도 있고, 뒤집기 애니메이션(card flip)이 필요할 수도 있어서. 컬링은 비용보다 일관성이 중요한 상황에서 켠다.

**오해 5: "삼각형 조립은 비용이 0이다."** 거의 0이지만, 인덱스 버퍼(index buffer)를 잘못 쓰면 비싸진다. 같은 정점을 여러 번 재사용하려고 인덱스를 쓰는데, 인덱스가 캐시를 깨면 정점 셰이더가 같은 정점을 여러 번 다시 실행한다(post-transform cache miss).

## ✨ 올바른 이해와 사용

프리미티브 조립의 정확한 흐름은 이렇다.

```text
[정점 셰이더 출력 스트림]
   │
   ▼
┌─────────────────────────┐
│ topology에 따라 묶기    │  triangle-list: 3개씩
│ (Primitive Assembly)    │  triangle-strip: 슬라이딩
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ Clip Space Culling      │  완전히 화면 밖이면 즉시 폐기
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ Clipping                │  부분적으로 밖이면 자르고 새 정점 생성
│ (Sutherland–Hodgman)    │  (특히 near plane)
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ Perspective Division    │  (x,y,z,w) → (x/w, y/w, z/w)
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ Viewport Transform      │  NDC → 픽셀 좌표
└──────────┬──────────────┘
           ▼
┌─────────────────────────┐
│ Back-face Culling       │  winding 검사 → 뒷면 폐기
└──────────┬──────────────┘
           ▼
       [래스터화]
```

WebGPU에서 이 단계의 설정은 파이프라인 객체에 들어간다.

```javascript
const pipeline = device.createRenderPipeline({
  // ...
  primitive: {
    topology: "triangle-list",   // 3개씩 묶기
    frontFace: "ccw",             // 반시계방향이 앞면 (기본)
    cullMode: "back",             // 뒷면 폐기 (기본은 "none")
  },
});
```

- `topology: "triangle-list"`: 정점 6개 → 삼각형 2개.
- `topology: "triangle-strip"`: 정점 6개 → 삼각형 4개 (인접한 두 정점을 공유).
- `cullMode: "back"`: 뒷면 컬링 활성화. UI는 보통 `"none"`.
- `frontFace: "ccw"`: 반시계방향이 앞면. OpenGL 전통. Direct3D는 CW가 기본.

UI 프레임워크 관점에서, Compose의 RenderEffect나 Flutter의 PictureRecorder는 모두 사각형을 `triangle-list`로 만들고 winding을 일관되게 유지한다.

## 🔬 내부 동작 원리

### Triangle Topology의 의미

```text
triangle-list (정점 6개):
  정점 인덱스: 0 1 2  3 4 5
  삼각형:      [0,1,2] [3,4,5]

triangle-strip (정점 6개):
  정점 인덱스: 0 1 2 3 4 5
  삼각형:      [0,1,2] [2,1,3] [2,3,4] [4,3,5]
               (winding이 자동으로 번갈아 가는 방식으로 묶임)
```

strip은 데이터를 줄이지만 winding 일관성에 주의해야 한다. UI는 거의 list만 쓴다.

### Sutherland–Hodgman 클리핑

화면 영역(또는 클립 공간 cube)에 부분적으로 걸친 삼각형을 자르는 알고리즘.

```text
6개 클리핑 평면: x = ±w, y = ±w, z = 0 (또는 -w), z = w
각 평면에 대해 polygon을 순차적으로 자른다.

알고리즘 (한 평면당):
  입력: polygon 정점 목록 [v0, v1, v2, ...]
  출력: 잘린 후의 정점 목록

  for each edge (vi, vj):
    if vi inside and vj inside:    출력에 vj 추가
    if vi inside and vj outside:   교차점 계산 후 추가
    if vi outside and vj inside:   교차점 추가, vj 추가
    if vi outside and vj outside:  아무것도 추가 안 함
```

삼각형 하나를 잘라낸 결과는 삼각형이 아닐 수 있다(사각형, 오각형). 그러면 GPU가 그 도형을 다시 삼각형으로 재분할한다(triangulation). 잘리는 삼각형 1개가 삼각형 3개로 늘 수 있다는 뜻. 그래서 카메라 바로 앞에 거대한 삼각형이 있으면 처리량이 늘어난다.

새로 생기는 정점에서는 보간 속성도 같이 계산된다. clip space 위치의 비율로 UV, 색 등이 보간된다.

### Back-face Culling과 Winding Order

삼각형의 앞뒤를 판정하는 방법: **화면 공간에서 정점 3개로 만든 외적(cross product)의 부호**.

```text
정점이 (v0, v1, v2) 순서로 주어졌을 때:
  edge1 = v1 - v0
  edge2 = v2 - v0
  cross = edge1 × edge2

  cross.z > 0 → 반시계방향 (CCW) → 앞면 (frontFace = "ccw"인 경우)
  cross.z < 0 → 시계방향 (CW)  → 뒷면
```

GPU는 화면 공간 좌표(perspective division 후)로 이 검사를 한다. 매우 빠른 정수/부동소수점 비교.

```text
앞면 (CCW):              뒷면 (CW):
       v0                       v0
      /  \                     /  \
     /    \                   /    \
    v2 ─── v1                v1 ─── v2
   (반시계)                   (시계)
```

3D 모델 export 도구가 winding을 잘못 만들면, 모델이 안 보인다. UI에서도 음의 스케일(`scale(-1, 1)`로 좌우 반전)을 주면 winding이 뒤집혀서 사라질 수 있다. 이때는 `cullMode: "none"`이거나 셰이더에서 처리.

### 인덱스 버퍼와 포스트-트랜스폼 캐시

정점이 여러 삼각형에 공유될 때(큐브의 한 모서리 정점이 3개 면에 속함), 인덱스 버퍼로 정점 셰이더 결과를 재사용할 수 있다. GPU에는 작은 캐시(보통 32~128 entries)가 있어, 최근에 처리된 정점 결과를 들고 있다. 인덱스가 그 캐시에 있으면 정점 셰이더를 다시 안 돌린다.

인덱스 순서를 캐시 친화적으로 재배열하는 게 **vertex cache optimization** (Forsyth, Tipsify 알고리즘). 3D 엔진들이 자동으로 한다.

## 💻 실험으로 확인하기

winding order의 효과를 직접 보자.

```javascript
// 같은 사각형을 winding을 바꿔서 그려본다
const vertsCCW = new Float32Array([
  -0.5,-0.5,  0.5,-0.5,  0.5,0.5,   // CCW 삼각형
  -0.5,-0.5,  0.5,0.5,  -0.5,0.5,
]);
const vertsCW = new Float32Array([
  -0.5,-0.5,  0.5,0.5,  0.5,-0.5,   // CW 삼각형
  -0.5,-0.5, -0.5,0.5,  0.5,0.5,
]);

// 파이프라인 A: cullMode="back" (뒷면 컬링)
const pipelineA = device.createRenderPipeline({
  // ...
  primitive: { topology: "triangle-list", frontFace: "ccw", cullMode: "back" },
});

// CCW로 그리면 보임, CW로 그리면 안 보임
```

확장 실험: 회전 행렬에 `scale(-1, 1)`을 곱한 후 그려보자. winding이 뒤집혀 사각형이 사라진다. 이걸 `cullMode: "none"`으로 바꾸면 다시 보인다.

클리핑 실험: 카메라 바로 앞을 통과하는 거대한 삼각형을 그리고 RenderDoc(또는 Chrome DevTools WebGPU 캡처)로 잡으면, 정점 3개가 4~5개로 늘어난 모습을 본다.

```javascript
// 거대한 삼각형이 near plane을 통과
const verts = new Float32Array([
  -10,-10, 0.1,    // 카메라 아주 가까이
   10,-10, 0.1,
    0, 10,-10,    // 카메라 뒤
]);
```

이 삼각형은 클리핑 후 새 정점들이 생겨 폴리곤이 바뀐다.

토폴로지 비교 실험: `triangle-strip`으로 사각형을 만들어보면 정점이 4개로 줄어든다.

```javascript
// strip: 4개 정점으로 사각형
const verts = new Float32Array([
  -0.5,-0.5,  0.5,-0.5,  -0.5,0.5,  0.5,0.5,
]);
// pipeline.primitive.topology = "triangle-strip"
```

## ⚡ 성능 임팩트

프리미티브 조립과 클리핑은 보통 매우 빠르다(고정 함수 하드웨어). 하지만 다음 경우에 비싸진다.

- **거대한 삼각형이 화면을 가로질러 들어올 때**: 클리핑이 자주 발생.
- **삼각형 수가 폭발할 때**: 백만 단위 삼각형이면 조립 처리량이 보일 수 있음.
- **작은 삼각형(<8픽셀)이 많을 때**: 조립은 빠르지만 다음 단계(래스터화)가 비효율적.
- **컬링 비활성**: 그릴 필요 없는 면이 다음 단계로 전달돼 프래그먼트 셰이더 비용 폭증.

UI 관점에서 가장 큰 비용은 **off-screen 영역의 culling 부재**다. RecyclerView/LazyColumn이 화면 밖 항목을 안 잘라내면, GPU가 클리핑해야 한다. CPU에서 잘라내는 게 100배 싸다.

## 🤔 트레이드오프

**컬링 켜기 vs 끄기**: 컬링은 뒷면 절반을 버려서 프래그먼트 비용을 절반으로 줄인다. 하지만 양면이 모두 보여야 하는 경우(투명 평면, UI 사각형)엔 끄거나 두 번 그려야 한다.

**인덱스 사용 vs 직접 정점 나열**: 인덱스는 메모리를 절약하고 정점 셰이더 결과를 캐시 재사용한다. 그러나 인덱스 자체가 메모리 대역폭을 먹는다. 정점이 작고 적으면 그냥 나열이 나을 수 있다.

**Strip vs List**: strip은 메모리 절약, 하지만 winding이 자동 번갈아 가는 특성 때문에 일부 모델은 분리해야 함. 현대 GPU는 list가 표준.

## 📌 핵심 정리

1. GPU 프리미티브는 점·선·삼각형뿐. 사각형은 삼각형 2개로.
2. Sutherland–Hodgman 알고리즘으로 화면 밖 영역을 자르고, 새 정점이 생길 수 있다.
3. 후면 컬링은 winding order(CCW/CW)로 판정. UI는 보통 컬링을 끔.
4. 인덱스 버퍼와 post-transform cache로 정점 셰이더 결과 재사용.
5. 컬링은 프래그먼트 셰이더 비용을 절반으로 줄이는 가장 싼 최적화.

## 🤔 생각해볼 문제

- 사각형 카드의 뒤집기 애니메이션(card flip)을 구현할 때 winding은 어떻게 처리해야 할까? 90도 회전한 순간 어떤 일이 일어나며, `cullMode`를 어떻게 설정해야 할까?
- 화면을 꽉 채우는 거대한 사각형(full-screen quad) 대신 거대한 삼각형 하나로 그리는 트릭이 있다. 왜 그게 클리핑 측면에서 유리할까?
- Sutherland–Hodgman이 만들어내는 새 정점에서 텍스처 좌표 보간은 어떻게 처리될까? 그게 원근 보간(perspective-correct interpolation)과 어떻게 관련 있나?

---

<div align="center">

[← 이전: 정점 셰이더](./02-vertex-shader.md) | [🏠 홈](../README.md) | [다음: 래스터화 →](./04-rasterization.md)

</div>
