# Chapter 6.6. 끊김(Jank) 진단 — 케이스 분류

> **🎯 핵심 질문**: 스크롤이 끊기는 그 순간, GPU 관점에서는 정확히 무엇이 보이며, 원인을 어떻게 분류하는가?

## 🔍 왜 이게 존재하는가

"끊긴다"는 사용자 표현은 모두 같지만, 원인은 전혀 다른 세 가지로 갈린다:

1. **CPU 준비 단계**(레이아웃, JS, recomposition)가 16.6ms를 넘어 GPU에 명령을 못 보냄.
2. **GPU 처리 단계**(셰이더, fragment, blend)가 16.6ms를 넘음.
3. **합성·표시 단계**(SurfaceFlinger, DisplayCompositor, vsync 동기화)가 어긋남.

이 세 가지는 증상은 비슷해도 해결책이 정반대다. 분류부터 정확히 하지 않으면 엉뚱한 곳을 최적화하게 된다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "끊기면 GPU가 느린 거다."** 통계적으로 모바일 UI jank의 60% 이상은 CPU(메인 스레드) 원인이다.

**오해 2: "프레임 첫 진입의 spike는 무시해도 된다."** 사용자는 첫 1초의 jank를 가장 강하게 기억한다. **셰이더 컴파일 jank**가 대표적 사례.

**오해 3: "Compose는 항상 빠르다."** 잘못된 `mutableStateOf` 위치 하나로 트리 전체가 recompose되면 메인 스레드 16ms를 손쉽게 넘긴다.

**오해 4: "SwiftUI 다이얼로그는 시스템이 합성한다."** 시스템 합성이지만, dim 백그라운드와 그림자 blur는 여전히 GPU 작업이다. 화면 전체 blur 다이얼로그는 명백한 GPU 비용을 만든다.

## ✨ 올바른 이해와 사용

진단 절차:

```
[Step 1] frame drop의 발생 패턴 본다
  - 한 번씩 띄엄띄엄?  → 셰이더 컴파일/메모리 할당 spike 의심
  - 연속 다발?          → 지속적 CPU·GPU bound 의심
  - 스크롤 중에만?      → invalidation/recompose 또는 raster 의심

[Step 2] 도구로 확인
  - Chrome Performance + chrome://tracing
  - Android Studio Profiler + Layout Inspector
  - Xcode Instruments + Hangs
  - Flutter DevTools "Timeline"

[Step 3] CPU/GPU/Composite 어느 단계가 문제인지 분류
  - 메인 스레드 트랙이 16ms 넘으면 CPU
  - GPU process 트랙이 16ms 넘으면 GPU
  - 둘 다 짧은데 표시 갭 있으면 합성

[Step 4] 단계별 처방
  - CPU: 작업 분할, recompose 최적화, off-thread, 메모이제이션
  - GPU: 셰이더 단순화, 해상도, overdraw, 대역폭, 배칭
  - Composite: 레이어 수, 합성 GPU, vsync 잠금
```

## 🔬 내부 동작 원리

**프레임 드롭 3분류 상세**:

### 1. CPU 준비 단계 jank

```
요구       VSync       VSync       VSync
 ▼          ▼           ▼           ▼
[CPU 18ms 작업........][...]  [.]   [.]
     ↑ 다음 VSync 이미 지남     드롭된 두 프레임
     │
     GPU에 명령 못 보냄 → 프레임 N 표시 못함
```

원인 패턴:
- React/Compose **recomposition 폭주**(잘못된 key, immutable 무시)
- 큰 JSON parse/JS 무한 루프
- 레이아웃 thrashing(JS에서 layout 강제 동기화)
- 메인 스레드에서 IO/CPU 무거운 작업

### 2. GPU 처리 단계 jank

```
CPU 빠름 → GPU 22ms 작업 → VSync 미스 → 드롭
 ▼          ▼
[CPU 3ms][GPU.........]  [...]  드롭
                    ▲ VSync
```

원인 패턴:
- **풀스크린 blur**(box-shadow 큰 값, backdrop-filter)
- **Overdraw 폭증**(반투명 카드 다수, dim 오버레이)
- **셰이더 컴파일 jank**(첫 등장 시 SkSL/PSO 컴파일)
- **고해상도 텍스처 캐시 미스**

### 3. 합성/표시 단계 jank

```
CPU OK + GPU OK이지만 합성기가 다 받지 못함
 ▼
[CPU][GPU]    [CPU][GPU]   [SurfaceFlinger 큐 가득]
                                        ↓ 한 프레임 표시 지연
```

원인 패턴:
- **레이어 수 폭증**(transform, opacity, will-change 남발)
- **하드웨어 오버레이 한계 초과**(Android composer가 GPU 합성으로 폴백)
- **vsync 동기화 오류**(스레드 잠금)

### 셰이더 컴파일 jank 사례

```
프레임 1~10: 정상 5ms
프레임 11:   23ms ← 새 PSO 등장, 컴파일 18ms
프레임 12+:  다시 5ms
```

Flutter SkSL 캐시, WebGPU PSO 워밍업, iOS Metal `MTLBinaryArchive`가 이 문제의 해결책. **앱 시작 시 PSO 미리 컴파일** 패턴.

### Browser scroll jank 사례

```
스크롤 시작 → CC 스레드: 새 타일 raster 큐잉
              ▼
              GPU process: raster 8ms × 3 타일 = 24ms
              ▼ 스크롤 위치는 OS가 즉시 따라가지만 새 타일은 빈 색
              사용자가 보는 것: 체커보드 패턴, 텍스트가 늦게 채워짐
```

해결: `content-visibility: auto`, virtual scroll, paint 영역 축소, `will-change: transform`을 신중히 사용.

### Compose recomposition jank

```kotlin
// 잘못된 패턴
@Composable
fun Screen() {
  var count = remember { mutableStateOf(0) }
  // count 갱신 시 Screen() 전체 재실행
  LargeListView(count.value)  // 1000개 항목 모두 재구성
}

// 올바른 패턴
LargeListView(items = items, key = { it.id })
val derivedCount by remember { derivedStateOf { count.value / 10 } }
```

Android Studio Layout Inspector의 "Recomposition Counts" 열로 어느 컴포저블이 폭주하는지 본다.

### SwiftUI 다이얼로그 jank

```swift
// .blur는 GPU 가우시안 패스를 트리거
.background(.ultraThinMaterial)  // 풀스크린 blur, GPU 6~12ms
```

`.ultraThinMaterial` 같은 backdrop blur는 풀스크린 1회 패스를 만든다. 다이얼로그 등장 시 첫 프레임 spike가 흔하다.

### Flutter SkSL 컴파일 jank

```
앱 첫 실행, ListView 스크롤 → ImageFilter 등장 → SkSL 컴파일 220ms 단발 spike
```

`flutter run --cache-sksl --purge-persistent-cache`로 SkSL 캐시 수집, 빌드 시 함께 패키징하면 첫 사용자도 spike 없음.

## 💻 실험으로 확인하기

**진단 워크플로**(웹):

1. Chrome DevTools `Performance` 탭 → 6x slowdown CPU 옵션으로 녹화
2. 드롭 프레임은 빨간 줄로 표시됨 — 그 시점 확대
3. Main 트랙이 길면 CPU bound
4. Main 트랙 짧은데 빨간 줄이면 → `chrome://tracing`으로 GPU 트랙 확인
5. GPU 트랙도 짧은데 드롭이면 → 합성 단계 의심, `cc` 트랙 확인

**진단 워크플로**(Android):

1. 개발자 옵션 → `Profile GPU rendering` ON
2. 화면 하단에 막대그래프 — 녹색 선(16ms) 넘는 막대 = 드롭
3. 막대 색으로 단계 식별: 파랑(input/animation), 빨강(execute=GPU), 노랑(swap), 보라(measure/layout)
4. 빨간 막대가 길면 GPU, 파랑/보라가 길면 CPU

**진단 워크플로**(iOS):

1. Xcode Instruments → `Animation Hitches` template
2. Hitch가 발생한 시점의 `Time Profiler`로 CPU 확인
3. `Metal System Trace`로 GPU 패스 분해

## ⚡ 성능 임팩트

| Jank 케이스 | 분류 | 진단 도구 | 처방 | 효과 |
|----|----|----|----|----|
| 첫 스크롤 220ms spike | GPU(SkSL) | Flutter Timeline | SkSL 캐시 빌드 | spike 제거 |
| Compose 리스트 16fps | CPU(recompose) | Layout Inspector | `key()`, `derivedStateOf` | 60fps |
| Web 페이지 스크롤 체커보드 | GPU(raster) | DevTools | `content-visibility` | 매끄러움 |
| SwiftUI 다이얼로그 등장 spike | GPU(blur) | Instruments | 블러 → solid + opacity | 1ms |
| Android 리스트 jank | CPU+GPU | Systrace | RecyclerView ViewHolder 재사용 | 30→60fps |
| 게임 첫 진입 다발 spike | GPU(PSO) | RenderDoc | PSO 워밍업 패스 | spike 제거 |

## 🤔 트레이드오프

- **워밍업 시간 vs 첫 사용자 경험**: PSO/SkSL 워밍업은 앱 시작 시간을 늘리지만 첫 인터랙션 jank를 없앤다.
- **레이어/캐시 사용 vs 메모리**: `RepaintBoundary`나 `will-change`로 캐시 만들면 jank는 줄지만 GPU 메모리 사용량이 늘어 다른 곳에서 압박.
- **virtual scroll vs 접근성/검색**: 화면 밖 항목을 안 그리면 빠르지만, 페이지 내 검색·접근성 트리에 영향.
- **profiler 항상 켜기 vs 측정 부담**: 운영 빌드에 GPU timestamp를 켜놓으면 1~2% 오버헤드.

## 📌 핵심 정리

- Jank는 **CPU 준비, GPU 처리, 합성** 세 단계 중 하나의 16ms 초과로 발생.
- 측정 없이 추측 금지. **Chrome tracing, Systrace, Xcode Instruments, Flutter Timeline** 중 타겟 맞춰 사용.
- 셰이더 컴파일 jank는 spike 패턴 — 워밍업으로 해결.
- Compose recomposition, SwiftUI backdrop blur, Browser raster checkerboard는 각자 다른 처방.
- **p99 frame time과 spike 패턴**이 진짜 사용자 경험의 지표.

## 🤔 생각해볼 문제

1. 스크롤 도중 빨간 막대(Android Profile GPU rendering)가 지속적으로 나온다. recycle 문제인지 GPU 문제인지 한 번에 확인할 한 가지 실험은?
2. SwiftUI `.ultraThinMaterial` 다이얼로그가 iPad에서는 60fps인데 iPhone 11에서는 jank가 난다. 어느 단계가 원인일 가능성이 가장 높은가?
3. PSO 워밍업을 너무 광범위하게 하면 앱 시작이 느려진다. 어떤 PSO를 우선 워밍업해야 하는가?
4. Web에서 `transform: translate3d(0,0,0)`로 강제 GPU 레이어를 만드는 패턴이 한때 유행했다. 지금 그게 권장되지 않는 이유는?

---

<div align="center">

[← 이전: GPU 프로파일링](./05-gpu-profiling.md) | [🏠 홈](../README.md) | [다음: 2D도 결국 GPU다 →](../ui-frameworks-and-gpu/01-2d-is-also-gpu.md)

</div>
