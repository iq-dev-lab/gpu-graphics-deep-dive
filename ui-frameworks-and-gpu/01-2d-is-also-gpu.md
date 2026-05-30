# Chapter 7.1. 2D도 결국 GPU다

> **🎯 핵심 질문**: 우리가 보는 버튼, 텍스트, 둥근 모서리, 그림자는 사실 GPU 안에서 무엇으로 환원되는가? "2D 그리기"라는 추상은 어디까지가 진짜이고 어디부터가 거짓말인가?

## 🔍 왜 이게 존재하는가

UI 개발자가 매일 다루는 것은 사각형(`div`, `Box`, `View`, `Container`)이다. 텍스트를 넣고, 둥근 모서리를 주고, 그림자를 깔고, 이미지를 띄운다. 우리는 이것을 "2D 렌더링"이라 부른다. 하지만 그 2D는 어디서 그려지는가? 더 이상 CPU의 소프트웨어 래스터라이저(software rasterizer)에서가 아니다. 2010년대 중반 이후 거의 모든 모던 UI 시스템 — Chromium, Android RenderThread, iOS Core Animation, Flutter — 은 **2D를 3D GPU 파이프라인 위에서 구현한다**.

이는 단순한 구현 디테일이 아니다. GPU가 "잘하는 것"과 "못하는 것"이 곧 UI 프레임워크의 성능 경계가 된다. GPU는 삼각형 수십만 개를 병렬 래스터라이즈하는 데 능하고, 픽셀당 셰이더(per-pixel shader)를 빠르게 실행한다. 반면 드로우콜(draw call) 자체에는 오버헤드가 있고, 텍스처 업로드와 셰이더 컴파일은 비싸다. 이 "GPU의 체질"이 곧 UI 프레임워크의 체질을 결정한다.

브라우저, Compose, SwiftUI, Flutter — 표면적으로는 완전히 다른 API를 제공하지만, 그 아래는 모두 같은 질문을 풀고 있다. **"이 UI 트리를 어떻게 삼각형과 텍스처로 환원할 것인가?"**

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "2D 렌더링은 CPU에서 그리는 것이다."**
2005년의 GDI, 2008년의 Cairo 시절에는 맞는 말이었다. 지금은 다르다. 브라우저의 `<canvas 2d>`조차 내부적으로 Skia를 통해 GPU로 간다. iOS의 `UIView`는 Core Animation을 통해 GPU 합성기로 간다. "이건 단순 2D니까 CPU로 충분해"라고 생각하는 순간, 실제로는 매 프레임 GPU가 일하고 있다는 사실을 놓친다.

**오해 2: "둥근 모서리(border-radius)와 그림자(box-shadow)는 그냥 그려준다."**
실제로는 둥근 모서리를 위해 픽셀 셰이더에서 거리 함수(SDF, Signed Distance Function)를 계산하거나, 알파 마스크 텍스처를 합성한다. 그림자는 가우시안 블러(Gaussian blur)를 위해 다중 패스 렌더링(multi-pass rendering)을 수행한다. "겨우 그림자 하나"가 실제로는 GPU에 별도 텍스처와 추가 패스를 요구한다.

**오해 3: "Compose나 SwiftUI는 선언적이니까 GPU랑 무관하다."**
선언적 API는 추상이고, 그 추상은 **그래픽 명령(draw commands)**으로 환원된 뒤 GPU 드로우콜로 변환된다. Compose는 Skia, SwiftUI는 Core Animation + Metal, Flutter는 Impeller/Skia를 거친다. 선언적이라고 해서 GPU 비용이 사라지는 것은 아니다.

**오해 4: "GPU니까 무한히 빠르다."**
GPU는 "동일한 셰이더로 많은 픽셀을 처리"할 때 빠르다. 매 사각형마다 다른 셰이더, 다른 텍스처, 다른 상태(state)를 요구하면 드로우콜이 폭증하고 상태 변경(state change) 오버헤드가 쌓인다. 100개의 다른 모양보다 1000개의 같은 모양이 GPU에는 훨씬 친화적이다.

## ✨ 올바른 이해와 사용

UI의 모든 시각 요소는 결국 **세 가지 원자(atom)**로 환원된다.

1. **삼각형(triangle)**: 사각형은 두 개의 삼각형. 원도 다각형으로 근사하거나 사각형 + 셰이더로 표현.
2. **텍스처(texture)**: 이미지, 글리프(glyph), 캐시된 레이어. GPU 메모리에 올라간 2D 픽셀 배열.
3. **셰이더(shader)**: 각 픽셀의 색을 결정하는 작은 프로그램. 둥근 모서리, 그라데이션, 블러, 색 보정 모두 셰이더의 역할.

올바른 멘탈 모델은 다음과 같다.

```
UI 요소           →  기하(geometry) + 텍스처 + 셰이더
─────────────────────────────────────────────────────
배경색 사각형      →  2 triangles + solid color shader
이미지            →  2 triangles + texture sample
둥근 사각형        →  2 triangles + SDF shader (or alpha mask)
그림자            →  blurred texture + blend
텍스트            →  N quads + glyph atlas texture + alpha shader
그라데이션         →  2 triangles + gradient shader
```

이렇게 환원하고 나면 성능을 예측하는 방법이 단순해진다. **"이 화면은 몇 개의 드로우콜, 몇 개의 셰이더 변경, 몇 MB의 텍스처를 만드는가?"**

## 🔬 내부 동작 원리

브라우저(Chromium/Skia)에서 `<div style="background: red; border-radius: 8px;">`이 그려지는 과정을 따라가 보자.

```
┌──────────────────────────────────────────────────┐
│ Layout: div의 크기 결정 (100x40 @ x=10,y=20)      │
└──────────────────────────────────────────────────┘
                  ↓
┌──────────────────────────────────────────────────┐
│ Paint: SkCanvas에 명령 기록                       │
│   canvas->drawRRect(rect, radius=8, paint(red)) │
└──────────────────────────────────────────────────┘
                  ↓
┌──────────────────────────────────────────────────┐
│ Skia GPU backend: 명령을 GPU 프리미티브로 변환     │
│   - 사각형 → 4 vertices (2 triangles)           │
│   - 둥근 모서리 → fragment shader가 SDF 계산      │
│   - red → uniform color                         │
└──────────────────────────────────────────────────┘
                  ↓
┌──────────────────────────────────────────────────┐
│ GPU 드로우콜: glDrawElements / vkCmdDraw         │
│   Vertex shader: 4개 정점 변환                   │
│   Fragment shader: 픽셀마다 모서리 거리 계산        │
│   if (dist > radius) discard;                   │
└──────────────────────────────────────────────────┘
                  ↓
              Framebuffer
```

**Compose**도 비슷하다. `Modifier.background(Color.Red, RoundedCornerShape(8.dp))`은 Skia의 `drawRoundRect`로 변환되어 같은 경로를 탄다 (Compose Multiplatform / Android의 Skia 백엔드 기준).

**SwiftUI**는 `RoundedRectangle().fill(.red)`가 Core Animation 레이어의 `cornerRadius` 속성 또는 `CAShapeLayer` path로 변환되고, Metal 셰이더로 합성된다.

**Flutter**는 `Container(decoration: BoxDecoration(color: Colors.red, borderRadius: BorderRadius.circular(8)))`이 `RenderObject` 트리에서 `Canvas.drawRRect`를 호출하고, Skia 또는 Impeller가 GPU 명령으로 번역한다.

**그림자**는 더 흥미롭다. `box-shadow: 0 4px 8px rgba(0,0,0,0.2)`의 처리:

```
1. 원본 모양을 오프스크린 텍스처(offscreen texture)에 그림
2. 가우시안 블러 셰이더 적용 (보통 separable: 가로 패스 + 세로 패스)
3. 블러된 결과를 원본 위치 아래에 합성
4. 그 위에 원본 그리기
→ 1개 사각형 = 최소 3개 패스, 1개 추가 텍스처
```

이래서 그림자가 비싸다.

## 💻 실험으로 확인하기

**실험 1: Chrome DevTools — Rendering 패널 → "Paint flashing"**
페이지를 스크롤하면서 어떤 영역이 다시 페인트되는지 본다. `border-radius`와 `box-shadow`가 있는 요소가 다른 요소보다 더 큰 영역에서 paint가 발생함을 확인할 수 있다.

**실험 2: Android GPU Inspector (AGI) 또는 Perfetto**
Compose 앱을 실행하고 GPU 트레이스를 떠보면, `RoundedCornerShape`을 쓴 화면이 `RectangleShape`보다 fragment shader 시간이 더 길다는 것을 확인할 수 있다.

**실험 3: Xcode Instruments — Core Animation 도구**
SwiftUI 앱에서 `Color.red`만 있는 화면과 `Color.red`에 `.shadow(radius: 8)`을 더한 화면의 GPU 시간을 비교. 후자는 오프스크린 렌더링(offscreen rendering)이 발생해 GPU 비용이 수 배로 뛴다.

**실험 4: Flutter DevTools — Performance Overlay**
Flutter에서 `BoxShadow`가 여러 개 겹친 화면과 그렇지 않은 화면의 raster thread 시간을 비교. shadow 개수가 늘어날수록 raster 시간이 선형으로 증가한다.

## ⚡ 성능 임팩트

- **솔리드 사각형 1만 개**: 모던 GPU에서 1ms 미만 (배치 처리 시).
- **둥근 사각형 1만 개**: 약 2-3배 비용 (fragment shader에서 SDF 계산).
- **그림자 100개**: 100개의 오프스크린 텍스처 + 블러 패스 → 수 ms 단위로 증가.
- **상태 변경 1000회 (셰이더/텍스처 스왑)**: 드로우콜 자체보다 상태 변경이 더 비싸짐.

핵심 원칙: **"GPU는 같은 일을 많이 시키는 데 강하다."** 100개의 사각형을 같은 셰이더, 같은 텍스처 아틀라스로 그리면 1개와 거의 같은 시간이 걸린다. 반면 100개의 사각형이 100개의 다른 텍스처를 쓰면 100번의 상태 변경이 발생한다.

## 🤔 트레이드오프

**GPU 2D의 장점:**
- 병렬성으로 인한 대량 처리 속도
- 셰이더로 표현력 확보 (그라데이션, 블러, 색 보정 등이 "공짜"에 가까움)
- 합성이 빠르므로 애니메이션과 스크롤이 부드러움

**GPU 2D의 단점:**
- 드로우콜 오버헤드와 상태 변경 비용
- 텍스처 메모리 사용 (특히 모바일에서 VRAM 압박)
- 셰이더 컴파일 jank (Flutter Skia의 SkSL 문제, 7.3에서 다룸)
- 작은 UI 한 번 그리기에는 오히려 CPU가 빠를 수 있음 (드로우콜 셋업 비용)

**프레임워크별 선택:**
- 브라우저: 일부 페인트는 CPU(software raster), 일부는 GPU. 합성은 항상 GPU.
- Compose: Skia 기반, 거의 모든 것이 GPU.
- SwiftUI: Core Animation을 통한 GPU 합성, 레이어 컨텐츠는 CPU/GPU 혼합.
- Flutter: 모든 그리기가 GPU(Skia 또는 Impeller).

## 📌 핵심 정리

- **모든 UI는 결국 삼각형 + 텍스처 + 셰이더로 환원된다.** 이것이 모던 UI 프레임워크의 공통 기반이다.
- **둥근 모서리, 그림자, 블러는 셰이더 트릭**이다. "무료"처럼 보이지만 fragment shader 비용이 있다.
- **GPU는 동질적 작업에 강하다.** 같은 셰이더와 텍스처로 많이 그리면 빠르고, 다양한 상태로 적게 그리면 느리다.
- Browser, Compose, SwiftUI, Flutter는 **각각의 API 표면 뒤에 같은 GPU 파이프라인**을 가진다.
- 성능 예측의 첫걸음은 "이 UI를 그리려면 몇 개의 드로우콜과 몇 MB의 텍스처가 필요한가"를 묻는 것이다.

## 🤔 생각해볼 문제

1. `border-radius: 50%`인 원 100개와 `border-radius: 0`인 사각형 100개의 GPU 비용 차이는 어디서 발생하는가? Fragment shader 관점에서 설명해 보라.
2. `box-shadow`가 여러 개 중첩된 카드 UI (예: 머티리얼 디자인의 elevation)에서 그림자 비용을 줄이려면 어떤 전략이 가능한가? (힌트: 미리 렌더링된 텍스처 캐시)
3. SwiftUI의 `.shadow`와 CSS의 `box-shadow`, Flutter의 `BoxShadow`는 모두 GPU에서 비싸다. 이들 중 하나라도 "공짜에 가까운" 그림자를 만들 방법은 무엇인가? (힌트: 9-patch, 오프스크린 캐시)

---

<div align="center">

[← 이전: Jank 진단](../rendering-performance/06-jank-diagnosis.md) | [🏠 홈](../README.md) | [다음: 합성(Compositing) →](./02-compositing-layers.md)

</div>
