# Chapter 7.3. Skia / Impeller — 2D 엔진의 GPU 번역

> **🎯 핵심 질문**: Chrome, Android, Flutter가 모두 쓰는 Skia란 정확히 무엇인가? Flutter가 왜 Impeller라는 새 엔진을 만들어야 했고, 그 이유가 된 "셰이더 컴파일 jank"는 어떤 메커니즘인가?

## 🔍 왜 이게 존재하는가

UI 프레임워크는 OS와 GPU API의 다양성을 직접 다룰 수 없다. 안드로이드는 OpenGL ES와 Vulkan, iOS는 Metal, 웹은 WebGL/WebGPU, 데스크톱은 OpenGL/Vulkan/DirectX. 만약 Compose가 직접 이 모든 API를 다뤘다면 코드량과 버그가 폭발했을 것이다.

해결책은 **추상화 레이어 — 2D 그래픽 엔진**이다. 위쪽으로는 통일된 2D API(`drawRect`, `drawPath`, `drawText`)를 제공하고, 아래쪽으로는 각 GPU 백엔드(OpenGL, Vulkan, Metal)로 번역한다. 대표가 Google이 만든 **Skia**다.

**Skia를 쓰는 곳**:
- Chrome/Chromium (모든 2D 렌더링)
- Android (Canvas API의 백엔드, 따라서 Compose도)
- Flutter (초기부터 현재까지의 주 엔진 중 하나)
- Firefox (일부)
- 다양한 데스크톱 앱

이 단일 엔진이 사실상 웹과 모바일 UI의 그래픽 표준이 되었다. 하지만 Skia의 한 가지 결정 — **런타임 셰이더 컴파일** — 이 Flutter에서 심각한 jank를 일으켰고, 그게 **Impeller**라는 새 엔진의 탄생 이유다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "Skia는 그냥 2D 라이브러리다."**
실제로는 GPU 백엔드(Ganesh, Graphite)와 CPU 백엔드를 모두 가진 거대한 시스템이다. SkSL이라는 자체 셰이딩 언어와 컴파일러까지 있다. "라이브러리"보다는 "그래픽 가상 머신"에 가깝다.

**오해 2: "Skia를 쓰면 모든 플랫폼에서 동일한 픽셀이 나온다."**
대부분 맞지만, 텍스트 렌더링은 OS별로 다르다. Skia가 글리프 래스터라이즈를 OS의 FreeType/CoreText/DirectWrite에 위임하기 때문. 안티앨리어싱 결과가 미세하게 다르다.

**오해 3: "Impeller는 Skia를 완전히 대체한다."**
Flutter 3.x에서 iOS는 Impeller로 기본 전환, Android는 점진적 전환. 데스크톱과 웹은 여전히 Skia. 두 엔진이 한동안 공존한다.

**오해 4: "셰이더 컴파일 jank는 옛날 얘기다."**
Impeller가 해결했지만, Skia 백엔드를 쓰는 Compose/브라우저에서는 여전히 동일한 문제가 잠재한다. 다만 다른 메커니즘으로 완화한다(미리 컴파일된 셰이더 캐시 등).

## ✨ 올바른 이해와 사용

**Skia의 구조**:

```
사용자 API: SkCanvas
  canvas->drawRect()
  canvas->drawPath()
  canvas->drawText()
       ↓
SkPicture (명령 큐, 직렬화 가능)
       ↓
GPU Backend (Ganesh = OpenGL/Vulkan, Graphite = 차세대)
       ↓
GPU 드로우콜
```

**SkPicture의 역할**: 그리기 명령을 객체로 기록해 두는 것. 나중에 다시 재생하거나, 다른 스레드/프로세스에서 실행하거나, 캐시할 수 있다. 브라우저의 Compositor Thread는 메인 스레드가 만든 SkPicture를 받아서 Raster Thread에서 실행한다.

**셰이더의 동적 생성**: Skia는 매번 같은 셰이더를 쓰는 게 아니라, 호출되는 명령 조합에 따라 **셰이더를 생성**한다. 예를 들어 "그라데이션 + 마스크 + 블렌드 모드 X"의 조합마다 새로운 SkSL 셰이더 코드가 만들어진다. 이 SkSL은 런타임에 GLSL/MSL/SPIR-V로 컴파일되어 GPU에 올라간다.

**이게 문제가 되는 이유**: 새 셰이더가 등장하는 첫 프레임에 컴파일이 일어난다. 셰이더 컴파일은 GPU 드라이버에서 수 ms ~ 수십 ms가 걸린다. **= 첫 프레임 jank**. iOS Metal 드라이버에서 특히 컸다.

**Impeller의 해결책**: 셰이더를 **빌드 타임에 미리 컴파일**한다. 런타임에는 정해진 셰이더 셋만 사용. 표현력을 약간 줄이는 대신 jank를 제거.

## 🔬 내부 동작 원리

Skia 명령이 GPU 드로우콜이 되는 흐름:

```
App (Flutter / Chrome / Compose)
        │
        │  canvas->drawRRect(rect, radius, paint)
        ▼
┌───────────────────────────────┐
│ SkCanvas                      │
│  명령을 SkPicture에 기록       │
│  [DrawRRect, paint state]     │
└───────────────────────────────┘
        │  playback
        ▼
┌───────────────────────────────┐
│ Skia GPU Backend (Ganesh)     │
│  명령 → GrOp (그래픽 연산)     │
│  GrOp 배칭 (같은 셰이더끼리)   │
│  필요한 SkSL 셰이더 생성/조회   │
└───────────────────────────────┘
        │
        ▼
┌───────────────────────────────┐
│ SkSL → 백엔드별 변환           │
│  → GLSL (OpenGL)              │
│  → SPIR-V (Vulkan)            │
│  → MSL (Metal)                │
└───────────────────────────────┘
        │  glCompileShader / etc
        ▼
┌───────────────────────────────┐
│ GPU 드라이버: 셰이더 컴파일     │
│  (첫 사용 시 5-50ms jank!)     │
└───────────────────────────────┘
        │
        ▼
    GPU 드로우콜
```

**Impeller의 흐름은 다르다**:

```
빌드 타임:
  Impeller 셰이더 셋(고정 N개) → 미리 컴파일 → 앱 번들에 포함

런타임:
  App → Impeller API → 미리 컴파일된 셰이더로 즉시 드로우콜
  (런타임 셰이더 컴파일 없음)
```

**프레임워크별 사용**:

- **Chrome**: Skia(Ganesh, 그리고 신규 Graphite로 이동 중). 셰이더 캐시를 디스크에 저장해 재시작 후에도 재컴파일 최소화.
- **Android (Compose 포함)**: Skia가 `Canvas`의 백엔드. HWUI(Hardware Accelerated UI)가 그 위에 있음. 셰이더 캐시 사용.
- **Flutter (현재)**: iOS는 Impeller, Android는 Impeller(점진적 전환), 데스크톱/웹은 Skia.
- **SwiftUI**: Skia를 쓰지 않음. Core Animation + Metal 직접 사용.

## 💻 실험으로 확인하기

**실험 1: Flutter — Skia에서 첫 그라데이션 frame 측정**
Flutter `--no-impeller` 옵션으로 실행해 Skia 백엔드를 강제. 처음 보이는 화면에서 `LinearGradient`, `BoxShadow`, `BackdropFilter` 같은 효과의 첫 등장 프레임에 jank 발생. DevTools의 Performance overlay에서 빨간 막대 확인.

**실험 2: Impeller로 같은 화면 측정**
`--enable-impeller`(현재 기본)로 같은 화면을 실행. 첫 프레임 jank가 사라지거나 크게 줄어듦.

**실험 3: Chrome — `chrome://gpu`**
GPU 정보 페이지에서 "Skia Renderer", "GPU Compositing" 상태 확인. `chrome://flags`에서 Graphite 백엔드 토글도 가능.

**실험 4: Android Studio — Skia GPU profiler**
Compose 앱의 GPU 트레이스에서 `glCompileShader` 호출이 첫 프레임에 몰리는지 확인.

**실험 5: Skia SkSL Inspector (디버그 빌드)**
Flutter 디버그 빌드에서 어떤 SkSL이 런타임에 생성되는지 로그로 확인 가능.

## ⚡ 성능 임팩트

- **Skia 첫 프레임 셰이더 컴파일**: iOS Metal에서 50-200ms급 jank 보고된 사례. 사용자가 새 화면에 진입한 첫 순간이라 더 거슬림.
- **Skia 정상 동작 시**: 단일 드로우콜 비용 ~10µs, 배칭으로 화면 전체 1-3ms 가능.
- **Impeller**: 셰이더 컴파일 jank가 거의 0. 단, 표현력이 제한적이라 일부 효과에서 약간 느릴 수 있음.
- **셰이더 캐시 효과**: 한 번 컴파일된 셰이더는 디스크 캐시 → 다음 실행에 즉시 사용. 첫 실행 후의 jank는 점차 사라짐.

## 🤔 트레이드오프

**Skia의 장점**:
- 거대한 표현력 (모든 2D 효과 가능)
- 성숙도, 다양한 플랫폼 지원
- 동적 셰이더 생성으로 유연성

**Skia의 단점**:
- 셰이더 컴파일 jank
- 셰이더 캐시 관리의 복잡성
- 백엔드별 미세한 차이

**Impeller의 장점**:
- 결정론적 성능 (jank 예측 가능)
- 모바일 GPU에 최적화
- 빌드 타임 검증

**Impeller의 단점**:
- 표현력 제한 (커스텀 셰이더가 어려움)
- 신규 엔진이라 버그가 남아 있음
- 일부 케이스에서 Skia보다 느림

**프레임워크의 선택**:
- 브라우저는 표현력이 우선 → Skia 계속
- Flutter는 모바일 jank 제거가 우선 → Impeller로 전환
- Compose는 Android의 Skia에 의존, 자체 선택권 없음
- SwiftUI는 처음부터 Apple이 통제 → Core Animation으로 같은 문제를 다른 방식으로 해결

## 📌 핵심 정리

- **Skia는 모던 UI의 사실상 표준 2D 엔진.** Chrome, Android, Flutter가 공유.
- Skia는 **명령 큐(SkPicture) → GPU 백엔드(Ganesh/Graphite) → 드라이버 셰이더 컴파일** 순으로 동작.
- 동적 셰이더 생성이 표현력의 원천이자 jank의 원인.
- **Impeller**는 빌드 타임 셰이더 컴파일로 jank를 해결. 대신 표현력 제한.
- SwiftUI만 Skia를 쓰지 않는다. Core Animation + Metal 직접 경로.

## 🤔 생각해볼 문제

1. Skia의 SkPicture는 왜 직렬화 가능해야 하는가? 브라우저 멀티프로세스 구조와 연결해서 설명해 보라.
2. Impeller가 "표현력을 제한"한다는 것은 구체적으로 어떤 효과를 어렵게 만드는가? 커스텀 셰이더 측면에서 생각해 보라.
3. Compose에서 첫 프레임 jank가 발생할 때, 그 원인이 Skia 셰이더 컴파일인지, 다른 것인지 어떻게 구분할 수 있는가?
4. 만약 Skia가 모든 셰이더를 빌드 타임에 미리 컴파일하려 한다면, 조합 폭발 문제를 어떻게 해결할 수 있는가?

---

<div align="center">

[← 이전: 합성(Compositing)](./02-compositing-layers.md) | [🏠 홈](../README.md) | [다음: Core Animation / RenderThread →](./04-core-animation-renderthread.md)

</div>
