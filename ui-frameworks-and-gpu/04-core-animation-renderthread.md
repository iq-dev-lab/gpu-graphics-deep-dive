# Chapter 7.4. Core Animation / RenderThread

> **🎯 핵심 질문**: iOS는 왜 UI 합성을 별도 프로세스(Render Server)에서 하는가? Android의 RenderThread는 왜 UI Thread와 분리되어야 했는가? 두 OS가 같은 문제를 다르게 해결한 방식은 결과적으로 무엇이 다른가?

## 🔍 왜 이게 존재하는가

모든 모던 OS의 UI 시스템에는 **메인 스레드의 jank가 화면 합성을 멈춰선 안 된다**는 공통 제약이 있다. 사용자가 앱이 응답 없을 때조차, 적어도 스크롤이나 시스템 애니메이션은 매끄러워야 한다. 이를 위해 OS는 합성을 메인 UI 스레드에서 떼어내는 구조를 만든다.

iOS는 일찍부터(2007년) **별도 프로세스인 Render Server(`backboardd`/`SpringBoard` 관련)**에서 모든 앱의 화면을 합성한다. 앱 프로세스는 Core Animation 레이어 트리만 만들어 IPC로 전송하고, 실제 GPU 합성은 시스템 프로세스가 담당한다.

Android는 **같은 프로세스 내 별도 스레드인 RenderThread**(Android 5.0, 2014)를 도입했다. UI Thread는 View 트리를 갱신하고 DisplayList를 만들고, RenderThread가 그 DisplayList를 GPU로 제출한다.

이 두 OS의 선택 — **프로세스 분리 vs 스레드 분리** — 은 보안, 성능, 책임 분배에서 미묘하게 다른 결과를 만든다. 그러나 본질적 목표는 같다. **"앱이 멈춰도 화면은 흐른다."**

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "iOS는 UIView의 그리기까지 Render Server에서 한다."**
아니다. 각 `UIView`/`CALayer`의 **컨텐츠 그리기**는 앱 프로세스에서 수행된다. Render Server는 **이미 만들어진 레이어 텍스처들을 합성**할 뿐. 그래서 `drawRect:`가 무거우면 여전히 앱이 jank를 겪는다.

**오해 2: "Android RenderThread가 모든 렌더링을 한다."**
RenderThread는 GPU에 명령을 제출하는 책임이지만, **DisplayList 구성과 invalidation 트리거는 여전히 UI Thread**. 메인 스레드가 막히면 새 프레임의 입력이 RenderThread에 도달하지 않는다.

**오해 3: "Compose나 SwiftUI는 이런 구조와 무관하다."**
Compose는 Android의 RenderThread 위에서 동작한다. SwiftUI는 Core Animation 위에서 동작한다. 즉 두 프레임워크의 jank 특성은 그 아래 OS의 합성 모델에 의해 강하게 규정된다.

**오해 4: "transform 애니메이션은 항상 메인 스레드와 독립적이다."**
일부만 그렇다. iOS의 `CABasicAnimation`은 Render Server에서 보간되므로 진짜로 독립적. Android의 `ObjectAnimator`는 UI Thread에서 값을 계산해 RenderThread로 전달하므로, UI Thread가 막히면 애니메이션도 멈춘다. (Android의 `RenderNodeAnimator`는 RenderThread에서 보간되어 독립적.)

## ✨ 올바른 이해와 사용

**iOS: Core Animation Render Server**

```
[App Process]                      [Render Server Process]
                                     (전용 시스템 프로세스)
UIView 트리                              │
   ↓                                    │
CALayer 트리 (with content textures)    │
   ↓  commit transaction                │
   ─────── IPC (CARenderServer) ──────►  │
                                         │
                                  Layer Tree 수신
                                  Metal 합성
                                  GPU 제출
                                  Display 출력
```

**핵심 특성**:
- 앱이 죽어도 마지막 합성된 화면은 살아있음 (잠시)
- 시스템 애니메이션(키보드, Control Center)은 앱과 무관
- 보안: 다른 앱의 레이어 컨텐츠 접근 불가

**Android: RenderThread**

```
[App Process]
┌────────────────────────────────────┐
│ UI Thread                          │
│  View 트리 갱신 (invalidate)        │
│  onMeasure / onLayout / onDraw     │
│  DisplayList 구성 (RenderNode)     │
└────────────────────────────────────┘
              ↓ syncFrameState
┌────────────────────────────────────┐
│ RenderThread                       │
│  DisplayList 받아 GPU 명령 변환     │
│  HWUI/Skia → OpenGL/Vulkan         │
│  SurfaceFlinger로 버퍼 제출         │
└────────────────────────────────────┘
              ↓
[SurfaceFlinger Process] (시스템 컴포지터)
  여러 앱의 Surface를 합성 → Display
```

**핵심 특성**:
- 앱 프로세스 내 스레드 분리 (IPC 비용 없음)
- 시스템 컴포지터(SurfaceFlinger)는 별도 프로세스 → 시스템 UI 분리
- UI Thread의 자바 객체 변경을 RenderThread가 안전하게 읽기 위한 sync 단계 필요

**SwiftUI**는 정확히 Core Animation 위에 얹혀 있다. View 트리가 CALayer 트리로 변환되어 Render Server로 전송된다.

**Compose**는 Android의 RenderNode 시스템을 활용한다. `Modifier.graphicsLayer`가 RenderNode 경계를 만든다.

**Flutter**는 자체 렌더링 파이프라인을 가져, iOS와 Android 양쪽에서 OS의 합성기를 거의 우회하고 단일 Surface에 모든 것을 그린다. 그 Surface가 OS 합성기에 의해 시스템 UI와 합성된다.

**브라우저(Chromium)**는 자체 Compositor를 가지지만, 결과 Surface는 OS 합성기(Render Server / SurfaceFlinger)로 들어간다.

## 🔬 내부 동작 원리

iOS에서 한 프레임의 흐름:

```
1. RunLoop wake-up (display link, 60/120Hz)
2. 앱의 UIView/CALayer 트리 갱신
3. layoutIfNeeded, drawRect/displayLayer 실행
   → 각 레이어의 contents가 텍스처로 GPU에 업로드
4. CATransaction commit
   → 변경된 레이어 정보 패키징
5. IPC로 Render Server에 전송 (Mach 메시지)
6. Render Server: Metal로 레이어 합성
7. CADisplayServer를 통해 화면 출력
```

Android에서 한 프레임:

```
1. Choreographer.doFrame() — VSYNC 신호
2. UI Thread: onMeasure → onLayout → onDraw
   onDraw가 Canvas로 그리지만, 실제로는 DisplayList(RenderNode) 갱신
3. UI Thread → RenderThread: syncFrameState (변경된 RenderNode 전달)
4. UI Thread는 다음 작업으로 복귀
5. RenderThread: DisplayList playback → GPU 명령 → SurfaceFlinger 큐에 buffer
6. SurfaceFlinger: 모든 앱의 Surface 합성 → Display
```

**프로세스 vs 스레드 분리의 결과**:

| 측면 | iOS Render Server | Android RenderThread |
|------|-------------------|----------------------|
| 격리 | 강함 (다른 주소공간) | 약함 (같은 프로세스) |
| IPC 비용 | 있음 (Mach IPC, 최적화됨) | 없음 (스레드 sync) |
| 시스템 보호 | 앱 크래시에도 시스템 UI 정상 | RenderThread는 보호되나 시스템 UI는 SurfaceFlinger |
| 애니메이션 독립성 | `CABasicAnimation` 자체적으로 보간 | `RenderNodeAnimator`만 자체 보간 |
| 디버깅 | 어려움 (IPC 너머) | 비교적 쉬움 |

## 💻 실험으로 확인하기

**실험 1: iOS — Render Server 격리 확인**
앱에서 무한 루프를 돌려 메인 스레드를 막아 보자. 앱 화면은 멈추지만, 위에서 내려오는 알림 센터/Control Center는 정상 작동. Render Server가 별도 프로세스라는 증거.

**실험 2: SwiftUI `.animation` vs Timer 기반 애니메이션**
`withAnimation { }`은 Core Animation 보간(Render Server) → 메인 스레드가 막혀도 동작. `Timer.publish`로 값을 갱신하는 방식 → 메인 스레드 의존.

**실험 3: Android Systrace / Perfetto에서 UI Thread vs RenderThread**
Compose 앱의 트레이스를 보면 두 스레드의 작업이 명확히 분리됨. UI Thread에서 Composition, RenderThread에서 GPU 제출. 둘 사이의 sync 구간이 jank 원인이 될 수 있음.

**실험 4: ObjectAnimator vs RenderNodeAnimator (Compose의 `animateXxxAsState` 내부)**
메인 스레드를 잠시 막아본다. Compose의 `animateFloatAsState`는 내부적으로 Choreographer + Composition 사이클을 타므로 영향을 받음. `Modifier.graphicsLayer { translationX = animated }`로 GPU 합성만 변하게 하면 부드러움 유지.

**실험 5: Flutter — `flutter run --profile` + Performance Overlay**
빨간 막대(UI thread)와 초록 막대(raster thread)를 별도로 표시. 둘이 어떻게 독립적으로 jank를 일으키는지 관찰.

## ⚡ 성능 임팩트

- **Render Server / RenderThread 분리의 효과**: 메인 스레드 부담 30-50% 감소 (실제 그리기 명령 변환을 떠넘김).
- **iOS Mach IPC 오버헤드**: 프레임당 수십 µs. 무시 가능.
- **Android UI→Render sync**: 보통 1ms 미만. 다만 sync 시점에 UI Thread가 막혀 있으면 RenderThread도 대기.
- **SurfaceFlinger 합성**: 정상 시 매우 빠름 (수 ms). 합성할 surface가 많으면 시스템 jank.

## 🤔 트레이드오프

**iOS Render Server (프로세스 분리)**:
- 장점: 강한 격리, 보안, 시스템 안정성
- 단점: IPC 복잡도, 디버깅 어려움

**Android RenderThread (스레드 분리)**:
- 장점: 가벼움, 디버깅 용이
- 단점: 같은 프로세스이므로 OOM/크래시에 함께 죽음, 격리 약함

**프레임워크별 결과**:
- SwiftUI: Core Animation의 강력한 자체 보간 활용 → 선언적 애니메이션이 진짜 메인 스레드와 분리됨
- Compose: RenderThread를 활용하지만, Composition 자체는 UI Thread → 메인 스레드 부담을 줄이려면 `graphicsLayer`로 변경을 가둬야 함
- Flutter: 자체 raster thread → OS 합성기와 별개의 jank 표면을 가짐
- 브라우저: 자체 Compositor Thread → 위 둘과 또 다른 층의 jank 분리

## 📌 핵심 정리

- iOS는 **프로세스 분리**(Render Server), Android는 **스레드 분리**(RenderThread). 같은 문제, 다른 답.
- 두 구조 모두 "메인 스레드가 막혀도 합성은 흐른다"는 목표를 공유.
- **SwiftUI는 Core Animation 위에서 큰 이득**을 본다 — 메인 스레드 독립적 애니메이션.
- **Compose는 RenderThread를 활용**하지만, Composition은 여전히 UI Thread → 신중한 설계 필요.
- Flutter와 브라우저는 OS의 합성 모델을 우회하거나 그 위에 자체 계층을 쌓는다.

## 🤔 생각해볼 문제

1. 만약 iOS가 Android처럼 스레드 분리로 갔다면 어떤 보안/안정성 트레이드오프가 발생했을까?
2. Compose의 `animateFloatAsState`가 메인 스레드 jank의 영향을 받는다면, 메인 스레드와 무관하게 부드러운 애니메이션을 만들려면 어떤 패턴을 써야 하는가?
3. SwiftUI에서 메인 스레드를 잠시 막아도 `.animation` 트랜지션이 진행되는 이유를 Core Animation 구조로 설명해 보라.
4. Flutter는 OS의 합성 모델을 일부 우회한다. 이 선택의 장단점은 무엇이며, 왜 일관성을 위해서는 합리적 선택일까?

---

<div align="center">

[← 이전: Skia / Impeller](./03-skia-impeller.md) | [🏠 홈](../README.md) | [다음: 텍스트 렌더링 →](./05-text-rendering-glyph-atlas.md)

</div>
