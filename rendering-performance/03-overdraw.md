# Chapter 6.3. Overdraw — 같은 픽셀을 여러 번 칠하는 낭비

> **🎯 핵심 질문**: 화면에 보이는 픽셀 하나가 왜 GPU에서는 5번, 7번씩 칠해지며, 어떻게 그 횟수를 줄일 수 있는가?

## 🔍 왜 이게 존재하는가

UI는 본질적으로 **레이어가 쌓이는 구조**다. 배경 위에 카드, 카드 위에 텍스트, 텍스트 위에 아이콘, 그 위에 다이얼로그, 다이얼로그 그림자, 반투명 오버레이. 각 레이어는 같은 픽셀 좌표에 다시 칠하는 작업을 만든다. GPU는 시키는 대로 한다—나중에 가려질 픽셀이라도 일단 셰이더를 돌려 색을 계산한다. 이 낭비가 **Overdraw**다.

Android UI 가이드라인이 "Overdraw 4배 이상이면 빨간 경고"라고 명시한 데는 이유가 있다. 모바일 GPU에서 풀스크린 4배 overdraw는 픽셀 셰이더 호출 수가 4배, fragment 단계 GPU 시간이 거의 4배가 된다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "투명도(alpha)는 가벼운 효과다."** 반대다. alpha blend가 켜진 픽셀은 **항상 그려진다**. 뒤의 픽셀을 가릴 수 없으니 early-z occlusion도 적용되지 않는다. 투명 위젯을 잔뜩 쌓으면 overdraw가 선형으로 누적된다.

**오해 2: "보이지 않으면 안 그린다."** 불투명한 큰 박스가 화면을 가려도, **렌더 순서가 뒤(=먼저 그려진 게 위라면)**라면 가려진 부분도 GPU는 다 그린다. 깊이 정렬·early-z·occlusion query를 명시적으로 활용해야만 절감된다.

**오해 3: "배경색은 깔아두는 게 안전하다."** Material 디자인에서 `windowBackground` → `Theme` 배경 → `Card` 배경이 3중으로 깔리면 풀스크린 3배 overdraw가 기본값이다. Android의 `<item name="android:windowBackground">@null</item>` 트릭이 여기서 나왔다.

**오해 4: "Compose나 SwiftUI는 자동으로 최적화한다."** Compose는 `Modifier.background`를 누적해 그릴 수도, 합칠 수도 있다. SwiftUI도 `.background()` 체이닝이 항상 합쳐지지 않는다. 디버그 도구로 직접 봐야 안다.

## ✨ 올바른 이해와 사용

Overdraw 최적화의 원리는 두 가지다:

1. **그릴 필요 없는 픽셀은 그리지 않는다** — 가린다는 사실을 GPU에 알려주기.
2. **그리는 픽셀의 셰이더를 가볍게 한다** — 어차피 그릴 거라면 픽셀당 비용을 낮추기.

구체적 전략:

- **불투명 객체를 먼저, 앞에서 뒤로(front-to-back) 정렬**: depth test가 뒤쪽 픽셀을 일찍 버린다(early-z).
- **반투명 객체는 뒤에서 앞으로(back-to-front) 정렬, 그리고 그릴 영역 최소화**.
- **풀스크린 alpha overlay를 fragment discard로 대체**: 완전 투명한 픽셀은 `discard`로 빠르게 종료.
- **카드 그림자(box-shadow)는 SDF 또는 9-patch로**: blur 큰 그림자는 픽셀당 수십 번의 텍셀 페치를 만든다.
- **Android `windowBackground` 비우기**, `clipToOutline`로 영역 제한, `RepaintBoundary`(Flutter)로 위젯 트리 캐시.

## 🔬 내부 동작 원리

GPU 픽셀 파이프라인:

```
프래그먼트 셰이더 후보 픽셀 생성
  └─ Early-Z 테스트 (셰이더 전에 깊이 검사)
       └─ 통과한 픽셀만 fragment shader 실행
            └─ 알파/blend 단계
                 └─ 프레임버퍼 R/W
```

문제는 **Early-Z는 불투명 + depth write가 켜진 경우만** 효과적이라는 점. 알파 블렌딩이 켜진 객체는 depth write를 끄는 게 일반적이고, 그 순간 뒤따라오는 픽셀의 early-z 활용도 막힌다.

모바일 TBDR(Tile-Based Deferred Rendering, Apple/ARM Mali/Qualcomm Adreno)에서는 한 타일(보통 32×32 픽셀) 안의 모든 드로우콜을 모은 뒤 깊이 정렬해서 **보이는 픽셀만 셰이딩**한다. TBDR 덕분에 불투명 객체의 overdraw 비용은 데스크톱보다 낮지만, 알파 블렌딩이 들어가면 TBDR도 모든 픽셀을 처리해야 한다.

**Overdraw 측정 시각화**(Android GPU Inspector 색상 코드):

| 색 | 의미 |
|----|----|
| 본래 색 | overdraw 0~1x (OK) |
| 푸른 빛 | 2x (괜찮음) |
| 녹색 | 3x (주의) |
| 분홍 | 4x (경고) |
| 빨강 | 5x+ (수정 필요) |

## 💻 실험으로 확인하기

**실험 1: 반투명 카드 N장 쌓기**(WebGL, 풀스크린 1920×1080).

```javascript
// alpha = 0.2인 풀스크린 quad N개
for (let i = 0; i < N; i++) {
  gl.uniform1f(uAlpha, 0.2);
  gl.drawElements(gl.TRIANGLES, 6, gl.UNSIGNED_SHORT, 0);
}
```

| N | GPU 시간 | overdraw |
|----|----|----|
| 1 | 0.6 ms | 1x |
| 4 | 2.3 ms | 4x |
| 8 | 4.5 ms | 8x |
| 16 | 9.2 ms | 16x — 풀스크린 fragment shader 9ms |

같은 셰이더가 풀스크린에서 픽셀 셰이더 호출 수가 N배 늘면 시간도 거의 정확히 N배.

**실험 2: Android `Show GPU overdraw`** 켜기. 개발자 옵션에서 활성화. 자주 쓰는 앱의 메인 화면이 빨간색으로 가득하면, 그것이 jank의 직접 원인.

**실험 3: Chrome `chrome://flags/#paint-rendering-stats`** 또는 DevTools Rendering 패널의 "Paint flashing"으로 어느 영역이 다시 칠해지는지 본다.

```
화면 전체 1920×1080 = 2.07M 픽셀
overdraw 1x: 2.07M shader 호출
overdraw 4x: 8.29M shader 호출  ← 모바일 60fps가 깨지는 임계
overdraw 8x: 16.6M shader 호출   ← 데스크톱도 위험
```

## ⚡ 성능 임팩트

| 케이스 | Before | After | 절감 |
|----|----|----|----|
| Android `windowBackground` 3중 | overdraw 3x, 6.8ms | `null` 처리, 2x, 4.1ms | 40% |
| 풀스크린 dimmed dialog 오버레이 | 5x, 9.2ms | dialog 영역만 dim, 1.2ms | 87% |
| SwiftUI `.background` 5단계 체이닝 | 5x | `.compositingGroup()`, 2x | 60% |
| Flutter `BoxShadow` 큰 그림자 | 12ms | SDF shadow shader | 2.1ms |
| Web 카드 8장 풀스크린 alpha | 8x | front-to-back 정렬 | 3x |

## 🤔 트레이드오프

- **Front-to-back 정렬 vs 배칭**: 정렬은 머터리얼 그룹화를 깨서 드로우콜이 늘 수 있다. opaque와 transparent를 분리해 opaque는 front-to-back, transparent는 back-to-front.
- **`discard` vs alpha blend**: `discard`는 early-z를 깨서 뒤따라오는 객체의 최적화를 막을 수 있다. TBDR에서 특히 비싸다.
- **`RepaintBoundary`/`compositingGroup` vs 메모리**: 캐시 레이어를 만들면 overdraw는 줄지만 텍스처 메모리가 늘고 합성 비용이 추가된다.
- **그림자/블러를 픽셀 셰이더로 vs 미리 렌더링**: 동적이면 셰이더, 정적이면 캐시한 9-patch가 답.

## 📌 핵심 정리

- Overdraw는 같은 픽셀을 N번 칠해 fragment shader 호출 수가 N배가 되는 현상.
- **반투명/blend는 Overdraw의 주범**, depth write가 꺼져 early-z 최적화도 막힌다.
- 모바일 TBDR은 불투명 overdraw에 강하지만 알파 누적에는 똑같이 취약.
- 측정 도구: Android GPU Inspector, Chrome Paint flashing, Xcode Color Blended Layers.
- 풀스크린 4x는 모바일 60fps 깨짐의 흔한 임계점.

## 🤔 생각해볼 문제

1. 같은 카드 그림자라도 SDF로 계산하는 것과 미리 렌더된 9-patch로 그리는 것의 overdraw·메모리 트레이드오프는?
2. 다크 모드 전환 시 풀스크린 dim 오버레이가 흔하다. 이를 overdraw 없이 구현하는 방법은?
3. TBDR이 알파 블렌딩에는 왜 강하지 않은가? 타일 단위 deferred 처리가 깨지는 이유.
4. SwiftUI `.background(Color.white)` 5개를 체이닝하면 GPU는 정말 5번 그리는가? Color hashable 최적화는 어디까지 작동하는가?

---

<div align="center">

[← 이전: 드로우콜 비용](./02-draw-call-cost.md) | [🏠 홈](../README.md) | [다음: 대역폭 병목 →](./04-bandwidth-bottleneck.md)

</div>
