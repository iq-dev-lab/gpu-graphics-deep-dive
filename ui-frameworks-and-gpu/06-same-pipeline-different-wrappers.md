# Chapter 7.6. 종합: 같은 파이프라인, 다른 포장

> **🎯 핵심 질문**: Browser, Compose, SwiftUI, Flutter — 네 개의 UI 프레임워크가 한 화면을 그릴 때, 그 아래에서 일어나는 일은 얼마나 같고 얼마나 다른가? 우리는 어떤 추상 위에서 일하고 있었는가?

## 🔍 왜 이게 존재하는가

이 챕터의 시작에서 던진 질문은 단순했다. **"UI 프레임워크의 화면 그리기와, GPU가 픽셀을 만드는 것은 같은 것인가, 다른 것인가?"**

지금까지의 다섯 문서가 답한 것은 이렇다.

- 7.1: UI는 결국 삼각형 + 텍스처 + 셰이더로 환원된다 — **공통 기반**.
- 7.2: 합성은 모든 모던 UI의 공통 패턴이다 — **공통 패턴**.
- 7.3: Skia/Impeller라는 2D 엔진이 그 환원을 수행한다 — **공통 엔진(부분적)**.
- 7.4: OS의 합성 모델(Render Server/RenderThread)이 그 위에 있다 — **공통 OS 계층**.
- 7.5: 텍스트조차 글리프 아틀라스라는 같은 패턴으로 처리된다 — **공통 트릭**.

결론은: **네 개의 프레임워크는 같은 GPU 파이프라인을 다르게 포장한 결과**다. 다르게 보이지만 같다. 그러나 그 "포장"이 무시할 수 없는 차이를 만든다. 어디서 jank가 일어나고, 어디에 성능 함정이 있는지, 어떤 추상이 무엇을 숨기고 무엇을 노출하는지 — 이게 진짜 차이의 영역이다.

이 마지막 문서는 7챕터 전체, 그리고 이 레포 전체의 결론이다. 그리고 다음 레포 **rendering-pipelines-compared**가 시작되는 지점이다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "프레임워크가 다르면 성능 특성도 완전히 다르다."**
부분적으로만 맞다. 같은 GPU 위에서 같은 파이프라인을 거치므로 **근본 한계는 같다**. 60fps에서 16.6ms 안에 처리해야 하는 것은 같고, 오버드로의 비용도 같고, 셰이더 컴파일 jank도 잠재적으로 같다. 다른 것은 "어떤 행동이 어떤 단계를 트리거하는가"다.

**오해 2: "Flutter는 자체 엔진이라 OS UI보다 빠르다 / 느리다."**
빠르지도 느리지도 않다. 같은 GPU를 쓴다. 다른 것은 통일된 동작과, OS 텍스트/접근성 통합의 결여. 성능보다 일관성 vs 통합성의 트레이드오프가 본질.

**오해 3: "SwiftUI/Compose는 선언적이라 추상이 두꺼워 무겁다."**
선언적 API 자체가 무거운 것이 아니라, 디핑/재구성(diffing/recomposition) 로직의 비용이 추가될 뿐. 그 비용은 보통 GPU 비용보다 훨씬 작다. 진짜 무거움은 여전히 GPU 단계에서.

**오해 4: "브라우저는 가장 느린 UI 환경이다."**
JS의 단일 스레드 한계는 있지만, 렌더링 파이프라인 자체는 가장 정교하게 최적화된 것 중 하나(Chromium의 Compositor Thread, GPU Process, Skia). 종종 네이티브보다 더 똑똑하게 합성한다.

## ✨ 올바른 이해와 사용

**네 프레임워크의 단면도**:

```
                Browser           Compose           SwiftUI          Flutter
              ─────────────────────────────────────────────────────────────
선언층       │   HTML/CSS/JSX  │  @Composable   │  View body     │  Widget tree
              ─────────────────────────────────────────────────────────────
디핑/재구성  │   React/Vue     │  Composition   │  View identity │  Element tree
              ─────────────────────────────────────────────────────────────
레이아웃     │   CSS layout    │  Measure/Layout│  Layout pass   │  RenderObject
              ─────────────────────────────────────────────────────────────
페인트 명령  │   SkPicture     │  Canvas/Skia   │  CALayer       │  Canvas/Skia
                                                  contents       │   or Impeller
              ─────────────────────────────────────────────────────────────
합성         │  CC Compositor  │  RenderNode    │  Render Server │  Layer tree
                Thread          tree (RT)         (별도 프로세스)   raster thread
              ─────────────────────────────────────────────────────────────
2D 엔진      │   Skia          │  Skia          │  Core Animation│  Skia/Impeller
                                                  + Metal         │
              ─────────────────────────────────────────────────────────────
GPU API      │ GL/Vulkan/Metal│ GL/Vulkan      │  Metal         │ Metal/Vulkan/GL
              ─────────────────────────────────────────────────────────────
                                  같은 GPU
              ─────────────────────────────────────────────────────────────
```

**같은 것**:
- GPU 하드웨어와 그 한계 (대역폭, fillrate, shader throughput)
- 삼각형 래스터라이즈, 텍스처 샘플링, 픽셀 셰이딩의 비용 모델
- 글리프 아틀라스, 합성 레이어 같은 핵심 트릭

**다른 것**:
- 어디에 추상의 비용이 있는가 (Composition vs View identity vs Element rebuild)
- 어디에서 jank가 자주 발생하는가 (메인 스레드, 셰이더 컴파일, 텍스처 업로드)
- 무엇을 명시적으로 제어할 수 있는가 (will-change, graphicsLayer, drawingGroup, RepaintBoundary)
- OS 통합의 정도 (텍스트, 접근성, 시스템 폰트)

## 🔬 내부 동작 원리: 네 프레임워크의 한 프레임

같은 "버튼 위에 그림자가 있는 카드"를 그리는 시나리오를 따라가 보자.

```
[Browser]
HTML → DOM → Style → Layout → Paint(SkPicture) → Commit
                                                  ↓
                                      Compositor Thread
                                                  ↓
                              Raster Thread (Skia GPU)
                                                  ↓
                                     GPU Process → Display

[Compose]
@Composable → Composition → LayoutNode tree → RenderNode (HWUI)
                                                  ↓
                                            UI Thread sync
                                                  ↓
                                            RenderThread
                                                  ↓
                                           Skia → GPU
                                                  ↓
                                       SurfaceFlinger → Display

[SwiftUI]
View body → Diffing → CALayer tree mutation → CATransaction commit
                                                  ↓
                                            IPC to Render Server
                                                  ↓
                                            Metal 합성
                                                  ↓
                                                Display

[Flutter]
Widget → Element → RenderObject → Layer tree → Scene
                                                  ↓
                                            Raster Thread
                                                  ↓
                                          Skia or Impeller
                                                  ↓
                                            OS Surface
                                                  ↓
                                       OS compositor → Display
```

**보이는 공통 패턴**:
1. 선언적 트리 → 변경 감지 → 명령 트리
2. 메인 스레드와 분리된 렌더링/합성 스레드(또는 프로세스)
3. 2D 엔진을 통한 GPU 번역
4. 최종적으로 OS 합성기를 거쳐 디스플레이

## 💻 실험으로 확인하기

**실험 1: 같은 화면을 네 프레임워크로 구현 후 GPU 트레이스 비교**
간단한 카드 리스트(이미지 + 텍스트 + 그림자)를 각 프레임워크로 만들고:
- Chrome DevTools Performance
- Android Studio Profiler / Perfetto
- Xcode Instruments
- Flutter DevTools

GPU 시간, CPU 시간, 메모리 사용량의 비교. 놀랍게도 비슷한 수치가 나오기도, 놀랍게도 큰 차이가 나오기도.

**실험 2: 잘못된 패턴이 각 프레임워크에서 어떻게 다른 jank를 일으키는가**
- 브라우저: 모든 곳에 `will-change: transform` → 레이어 폭증
- Compose: 리스트 항목마다 `graphicsLayer` 누락 → 부모 재페인트
- SwiftUI: `.shadow` 남용 → 오프스크린 렌더링
- Flutter: `RepaintBoundary` 누락 → 애니메이션이 형제 위젯 재페인트 유발

같은 종류의 실수가 비슷한 형태의 jank를 만든다.

**실험 3: 동일한 컨텐츠를 다양한 렌더링 백엔드에서**
Flutter Skia vs Impeller, Compose Vulkan vs OpenGL, Chrome Skia Ganesh vs Graphite. 같은 위 추상에서 같은 코드를 돌려도 GPU 백엔드에 따라 다른 결과.

## ⚡ 성능 임팩트: 한눈에 보는 매핑

| 함정 | Browser | Compose | SwiftUI | Flutter |
|------|---------|---------|---------|---------|
| 오버드로 | layer 과다 / `position: fixed` 남용 | overlapping `Box` | nested `ZStack` + opacity | `Stack` + 투명 위젯 |
| 합성 누락 | `will-change` 없음 | `graphicsLayer` 누락 | 자동(거의 안 일어남) | `RepaintBoundary` 누락 |
| 셰이더 jank | 첫 페인트 시 | 첫 프레임 | Core Animation 자체 캐시 강함 | Skia 백엔드 시 발생 → Impeller로 해결 |
| 텍스트 무효화 | font-size 변화 | fontSize animate | dynamic type 변경 | TextStyle 변화 |
| 메인 스레드 jank | JS long task | UI Thread long task | View body 비용 (재구성) | UI thread + raster thread |
| 메모리 폭증 | layer 너무 많음 | RenderNode 많음 | 큰 CALayer | 텍스처 캐시 + Skia atlas |

이 표는 다음 레포(**rendering-pipelines-compared**)에서 더 깊이 다루는 출발점이다.

## 🤔 트레이드오프: 무엇을 골라야 하는가

각 프레임워크의 성능 트레이드오프는 결국 **"어떤 추상이 무엇을 자동화하고 무엇을 노출하는가"**다.

- **브라우저**: 강력한 자동화(레이어 자동 승격, 디스크 셰이더 캐시) + 명시 제어(`will-change`). 가장 정교한 합성기. 비용은 JS 단일 스레드.
- **Compose**: Android의 RenderThread를 활용하나 Composition은 UI Thread → 메인 스레드 보호가 핵심 과제. `graphicsLayer`로 명시 제어.
- **SwiftUI**: Core Animation의 강력한 자체 보간으로 가장 부드러운 메인 스레드 독립 애니메이션. 트레이드오프는 디버깅 가시성 낮음.
- **Flutter**: OS 우회로 통일된 동작, raster thread로 메인 스레드 보호 강함. 트레이드오프는 OS 통합(텍스트, 접근성) 부족, 셰이더 jank.

**가장 중요한 인사이트**: 어떤 프레임워크를 쓰든, **결국 GPU와 OS 합성 모델을 이해해야 jank를 진단할 수 있다**. 프레임워크별 도구(DevTools, Profiler, Instruments, Flutter DevTools)는 결국 같은 질문을 한다. "어디서 시간이 가는가?" 그리고 그 답은 항상 비슷한 곳에 있다 — 메인 스레드 너무 바쁨, 합성 누락, 셰이더/텍스처 캐시 미스, 오버드로, 텍스트 캐시 무효화.

## 📌 핵심 정리

- **네 프레임워크는 같은 GPU 파이프라인의 다른 포장**이다.
- 공통 요소: 선언적 트리 → 디핑 → 페인트 명령 → 합성 → GPU → 디스플레이. 모두가 이 흐름을 가진다.
- 차이는 추상의 위치와 자동화 정도에 있다. 어디서 메인 스레드 비용이 나고, 어디서 GPU jank가 나는지의 패턴이 다르다.
- **모든 프레임워크에서 같은 종류의 함정이 다른 이름으로 나타난다**: 오버드로, 합성 누락, 셰이더 컴파일, 텍스트 캐시 무효화, 메인 스레드 jank.
- 프레임워크의 추상은 GPU 비용을 숨길 수는 있어도 없앨 수는 없다. **GPU 모델을 이해해야 진짜 성능 작업이 가능하다**.

## 🤔 생각해볼 문제: 시리즈를 마치며

1. 이 시리즈를 처음 시작할 때 "왜 UI가 jank를 일으키는지" 어떻게 설명했을지 떠올려 보라. 지금은 같은 질문에 GPU 파이프라인, 합성 모델, 글리프 아틀라스 같은 개념으로 답할 수 있는가?
2. 만약 새로운 UI 프레임워크를 설계한다면, 이 챕터에서 다룬 네 프레임워크 중 무엇의 어떤 결정을 차용하고 무엇을 피하겠는가?
3. "UI 프레임워크는 결국 GPU에 명령을 보내는 컴파일러다"라는 명제에 동의하는가? 동의하든 않든, 이 관점이 일상의 UI 개발에 어떤 영향을 주는가?
4. 다음 레포 **rendering-pipelines-compared**에서는 이 네 프레임워크를 같은 시나리오로 깊이 비교한다. 당신이 가장 알고 싶은 질문은 무엇인가?

---

## 7장을 마치며: 시리즈의 회고

이 레포 **GPU & Graphics Pipeline Deep Dive**는 한 문장에서 시작했다. **"UI 프레임워크로 화면을 그리는 것과, GPU가 픽셀을 어떻게 만드는지 알고 설계하는 것은 다르다."**

1장에서 GPU 하드웨어의 SIMT와 워프(warp), 2장에서 그래픽 파이프라인의 vertex → fragment 흐름, 3장에서 셰이더의 본질, 4장에서 메모리 대역폭과 캐시, 5장에서 동기화와 VSYNC, 6장에서 렌더링 성능과 jank 진단을 다뤘다.

그리고 7장에서 그 모든 것이 우리가 매일 다루는 UI 프레임워크와 어떻게 연결되는지를 보았다. **2D도 GPU다. 합성은 모든 모던 UI의 패턴이다. Skia/Impeller가 그 번역을 수행한다. OS 합성 모델이 그 위에 있다. 텍스트조차 글리프 아틀라스다. 그리고 모든 프레임워크는 같은 파이프라인의 다른 포장이다.**

이제 다음 레포 **rendering-pipelines-compared**로 넘어간다. 거기서는 같은 사용자 시나리오(스크롤, 애니메이션, 텍스트 입력)를 네 프레임워크로 실제 구현하고, 프로파일러로 측정해, 어디서 같고 어디서 다른지를 코드 레벨로 확인한다. 추상의 차이가 코드의 차이로, 코드의 차이가 GPU 트레이스의 차이로 어떻게 흘러가는지를.

UI 개발자가 GPU를 이해하는 이유는 GPU 프로그래머가 되기 위함이 아니다. **자신이 만드는 추상이 어떤 물리적 비용을 만드는지 알고 설계하기 위함**이다. 그게 이 시리즈가 추구한 단 하나의 목표였다.

---

<div align="center">

[← 이전: 텍스트 렌더링](./05-text-rendering-glyph-atlas.md) | [🏠 홈](../README.md) | [🧬 다음 레포: rendering-pipelines-compared →](https://github.com/dev-book-lab/rendering-pipelines-compared)

</div>
