# Chapter 7.2. 합성(Compositing) — 레이어를 GPU에서 합치기

> **🎯 핵심 질문**: 브라우저 DevTools에서 보는 "Composite" 단계는 정확히 무엇을 하는가? `will-change: transform`은 왜 마법처럼 부드러워 보이는가? 그리고 그것은 정말 공짜인가?

## 🔍 왜 이게 존재하는가

UI는 매 프레임 처음부터 다시 그릴 수 없다. 60Hz 화면에서 16.6ms 안에 모든 픽셀을 결정해야 하는데, 1080p에서 200만 픽셀, 4K에서 800만 픽셀이다. 매번 모든 픽셀을 재계산하면 단순 스크롤조차 버겁다.

해결책은 **레이어(layer)와 합성(compositing)**이다. UI를 여러 개의 독립적인 비트맵(레이어)으로 미리 그려두고, 매 프레임에는 그 레이어들을 GPU에서 위치만 바꿔서 합치는 것이다. 헤더는 한 번 그려두고 캐싱, 본문도 한 번 그려두고 캐싱, 스크롤 시에는 본문 레이어의 Y 위치만 -1px씩 옮긴다. 이러면 매 프레임 다시 "그리는" 것은 없고, **합치기(composite)**만 일어난다.

이 모델은 1990년대 Quartz Compositor(macOS)에서 시작해, Core Animation(iOS 2007), Android Hardware Compositor(HWC), 그리고 Chromium의 Compositor Thread로 표준이 되었다. **"페인트(paint)는 비싸지만 합성(composite)은 싸다"**는 것이 모든 모던 UI의 전제다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "`will-change: transform`을 모든 곳에 박으면 빨라진다."**
이 속성은 브라우저에게 "이 요소를 별도 레이어로 승격(promote)해 두라"는 힌트다. 레이어가 되면 변환(translate, scale)이 GPU 합성기에서 처리되므로 빨라진다. 그러나 레이어마다 별도의 텍스처 메모리가 필요하다. 1000개 요소에 `will-change`를 박으면 수백 MB의 VRAM이 소모되어 모바일에서는 오히려 OOM이 발생한다.

**오해 2: "transform: translateZ(0)는 마법의 GPU 가속 트릭이다."**
2010년대 초반 모바일 사파리 시절에는 사실이었다. 그러나 지금의 Chromium은 훨씬 똑똑해서, 필요할 때만 레이어를 승격한다. 무의미한 `translateZ(0)`은 오히려 합성 트리(compositor tree)를 더럽혀 디버깅을 어렵게 한다.

**오해 3: "합성기는 그냥 픽셀을 옮기는 단순 작업이다."**
실제로는 z-index 정렬, 클리핑, 블렌딩, 오버플로우 처리, 스크롤 오프셋 계산 등 복잡한 일을 한다. 레이어 수가 많아지면 합성 자체도 무거워진다.

**오해 4: "Compose/SwiftUI는 레이어를 직접 다루지 않으니 이 문제와 무관하다."**
Compose의 `graphicsLayer { }` modifier, SwiftUI의 `.drawingGroup()`이 정확히 같은 일을 한다 — "이 서브트리를 별도 텍스처에 캐싱한 뒤 합성하라"는 명령이다. Flutter의 `RepaintBoundary`도 동일한 개념이다.

## ✨ 올바른 이해와 사용

올바른 멘탈 모델:

```
파이프라인:  Layout → Paint → Composite
              느림     보통     빠름
            (DOM)    (Skia)   (GPU 합성)
```

**Paint**: 각 레이어를 비트맵 텍스처에 그리는 단계. CPU에서 Skia 명령을 만들고, GPU에서 텍스처로 래스터라이즈. 비용이 크다. 변경이 있는 레이어만 다시 페인트.

**Composite**: 페인트된 레이어들을 화면에 합치는 단계. GPU에서 텍스처 N장을 변환(transform, opacity, clip)하며 그린다. 매 프레임 수행되지만 매우 싸다.

**언제 레이어로 승격할까?**

- 자주 변경되는 요소이지만 컨텐츠 자체는 변하지 않을 때 (transform/opacity 애니메이션)
- 독립적으로 스크롤되는 컨테이너
- 3D 변환, fixed positioning 등 합성기가 별도 처리해야 하는 경우

**언제 승격하지 말까?**
- 컨텐츠가 매 프레임 바뀌는 경우 (어차피 페인트가 매번 일어남)
- 메모리가 부족한 환경에서 많은 요소를 승격하려 할 때
- 자식 요소가 너무 많아 텍스처 크기가 거대해질 때

## 🔬 내부 동작 원리

Chromium의 합성 파이프라인:

```
Main Thread (Renderer)
┌─────────────────────────────────────┐
│ HTML/CSS → DOM                      │
│ Layout (geometry 계산)               │
│ Paint (SkPicture 명령 기록)         │
│ Layer Tree 구성                     │
└─────────────────────────────────────┘
              ↓ commit
┌─────────────────────────────────────┐
│ Compositor Thread                   │
│ Layer Tree 복제 (CC layer tree)     │
│ 어떤 타일을 래스터라이즈할지 결정       │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│ Raster Threads / GPU Process        │
│ SkPicture → 텍스처 타일             │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│ GPU: 합성                            │
│ 타일들 + transform/opacity → 화면    │
└─────────────────────────────────────┘
```

핵심은 **Compositor Thread가 메인 스레드와 분리**되어 있다는 것. JavaScript가 메인 스레드를 막아도, 이미 페인트된 레이어가 있다면 합성기는 계속 60fps로 스크롤 애니메이션을 진행할 수 있다. 이게 `transform/opacity` 애니메이션이 "JS 멈춤에도 부드러운" 이유다.

**Compose**에서는 `Modifier.graphicsLayer`가 같은 역할:
```
Composable 트리 → LayoutNode 트리 → RenderNode (Android HW Layer)
                                    ↓
                                  Skia 합성
```
`RenderNode`는 Android의 하드웨어 레이어로, transform/alpha 변경 시 다시 페인트 없이 합성만 수행.

**SwiftUI / Core Animation**:
```
View 트리 → CALayer 트리 (각 노드가 별도 텍스처)
            ↓
          Render Server (별도 프로세스)
            ↓
          Metal 합성
```
`CALayer`는 처음부터 합성을 전제로 설계되었다. `transform`, `opacity`, `position` 변경은 GPU 합성에서 처리된다.

**Flutter**:
```
Widget → Element → RenderObject → Layer Tree
                                  ↓
                                Skia/Impeller
```
`RepaintBoundary`는 명시적으로 합성 경계를 만든다. 그 안쪽의 변경은 바깥 레이어의 페인트를 발생시키지 않는다.

## 💻 실험으로 확인하기

**실험 1: Chrome DevTools → Rendering → Layer borders**
페이지의 모든 합성 레이어가 노란 테두리로 표시된다. `will-change: transform`을 추가하기 전후로 레이어 수를 비교해 보자.

**실험 2: Chrome DevTools → Layers 패널**
각 레이어의 메모리 사용량, 크기, 페인트 횟수를 확인. 의도치 않게 거대한 레이어가 만들어지면 여기서 보인다.

**실험 3: Android Studio Layout Inspector + Profiler**
Compose 화면에서 `graphicsLayer`를 적용한 컴포넌트가 별도 RenderNode로 표시되는지 확인.

**실험 4: Instruments → Core Animation**
SwiftUI 앱에서 `.drawingGroup()` 적용 전후의 "Color Offscreen-Rendered Yellow" 비율을 확인. 잘못 쓰면 오히려 오프스크린 패스가 늘어난다.

**실험 5: Flutter DevTools → Layers**
`RepaintBoundary`로 감싸기 전후, 애니메이션이 동작하는 부모/형제 위젯의 재페인트가 어떻게 달라지는지 확인.

## ⚡ 성능 임팩트

- **레이어 승격 잘 함**: 60fps 부드러운 transform/opacity 애니메이션. 메인 스레드가 막혀도 합성기는 계속 작동.
- **레이어 승격 못함**: 매 프레임 페인트 → 메인 스레드 부담 → JS jank → 스크롤 끊김.
- **레이어 과다**: 텍스처 메모리 폭증. 모바일에서 200MB+의 VRAM은 OS가 백그라운드 앱을 죽이는 신호.
- **레이어 합성 자체의 비용**: 레이어가 수십 개를 넘으면 합성 자체도 ms 단위 비용. 특히 오버드로(overdraw) 발생 시.

## 🤔 트레이드오프

**레이어 분리의 이득**:
- 변경되지 않는 부분은 페인트 비용 절감
- transform/opacity 애니메이션이 메인 스레드와 독립적으로 부드럽게
- 부분 업데이트가 가능

**레이어 분리의 비용**:
- 텍스처 메모리 (레이어 크기 × 4바이트 × 디바이스 픽셀 비율²)
- 합성기에서의 처리 비용
- 디버깅 복잡도 (어디서 페인트가 일어나는지 추적 어려움)

**프레임워크별 트레이드오프**:
- 브라우저: 자동 + 수동(`will-change`). 자동이 똑똑해졌지만 큰 페이지에서는 여전히 수동 튜닝 필요.
- Compose: `graphicsLayer`는 명시적. 잊으면 애니메이션이 부모 재구성을 유발.
- SwiftUI: 거의 자동. `.drawingGroup()`은 오프스크린이라 비싼 편.
- Flutter: `RepaintBoundary`가 명시적. 리스트의 각 아이템에 자동으로 추가되어 있음.

## 📌 핵심 정리

- **Composite = 페인트된 레이어를 GPU에서 합치는 단계.** 매 프레임 일어나지만 매우 싸다.
- **레이어 승격은 양날의 검**이다. transform/opacity 애니메이션은 빨라지지만 메모리를 먹는다.
- `will-change`, `graphicsLayer`, `.drawingGroup()`, `RepaintBoundary` — 이름은 다르지만 같은 개념이다.
- 합성기 스레드가 메인 스레드와 분리되어 있어, JS/UI 코드가 멈춰도 transform 애니메이션은 살아남는다.
- **"무엇이 변하는가"에 맞춰 레이어를 설계하라.** 컨텐츠가 변하는 부분은 자식 레이어, 위치만 변하는 부분은 별도 합성 레이어.

## 🤔 생각해볼 문제

1. `will-change: transform`을 페이지의 100개 요소에 모두 적용하면 어떤 일이 생기는가? 메모리 사용량을 어떻게 추정할 수 있는가?
2. Compose에서 `Modifier.offset { }`과 `Modifier.graphicsLayer { translationX = ... }`은 둘 다 요소를 옮긴다. 합성 관점에서 둘의 차이는 무엇이며, 언제 어떤 것을 써야 하는가?
3. SwiftUI의 `.drawingGroup()`을 List의 각 행에 적용하면 어떤 일이 일어나는가? 왜 이것이 안티패턴일 수 있는가?
4. Flutter의 `RepaintBoundary`가 리스트 아이템마다 자동으로 추가되는 이유를 합성 관점에서 설명해 보라.

---

<div align="center">

[← 이전: 2D도 결국 GPU다](./01-2d-is-also-gpu.md) | [🏠 홈](../README.md) | [다음: Skia / Impeller →](./03-skia-impeller.md)

</div>
