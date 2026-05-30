# Chapter 3.5. 셰이더 디버깅 — 값 시각화와 캡처

> **🎯 핵심 질문**: 셰이더 안에는 `printf`도 breakpoint도 없는데, 픽셀 200만 개에서 동시에 일어나는 계산의 오류를 어떻게 찾는가?

## 🔍 왜 이게 존재하는가

셰이더는 SIMD로 병렬 실행되어 일반적인 디버거가 무력하다. fragment 셰이더 한 번에 stop을 걸면 어느 픽셀의 어느 warp에서 멈출지 정의할 수도 없다. 출력은 결국 색뿐. 그래서 셰이더 디버깅의 본질은 **"중간값을 화면 색으로 만들어 눈으로 확인하기"** 다.

이게 단순한 트릭이 아니라 GPU 프로그래밍의 표준 방법론이다. RenderDoc, Xcode GPU Capture, Spector.js, Nsight Graphics 같은 도구들이 모두 같은 원리 위에 서 있다 — 셰이더가 실제로 출력한 값을 잡아내고, 입력 상태(드로우콜·바인딩·텍스처·uniform)를 한 프레임 분량 통째로 저장해서 사후에 살펴본다.

UI 개발자도 이걸 알아야 한다. Flutter Inspector나 Compose Layout Inspector는 위젯 트리만 보여준다. 실제로 GPU에 어떤 셰이더가 올라가고 어떤 텍스처가 어떻게 샘플링되는지는 Spector.js나 Xcode RenderDoc으로 봐야 한다. "왜 스크롤이 60fps에 못 미치냐"의 답이 그 한 단계 아래에 있다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1. "셰이더 디버깅은 그냥 코드를 읽으면 된다"**
WGSL/GLSL 코드는 짧지만 컴파일러 최적화, 보간된 값, 텍스처 캐시 동작 때문에 실행 흐름이 코드와 정확히 일치하지 않는다. 실제 출력값을 보지 않으면 추측에 그친다.

**오해 2. "이상하면 검은색이 나온다"**
그렇지 않다. NaN은 어떤 색으로 변환될지 정의되지 않고, normalize에 zero vector를 넣으면 inf가 나오고, 음수 색은 클램프되어 잘려 보인다. **"검정"은 "정상이지만 어두움"일 수도 있고 "완전히 깨졌음"일 수도 있다.** 구분하려면 값 자체를 직접 시각화해야 한다.

**오해 3. "Spector.js 같은 캡처 도구는 게임 개발자용"**
UI에도 똑같이 유용하다. React Native, Flutter web, Three.js로 만든 웹 UI에서 드로우콜 수, 셰이더 종류, 상태 변경 횟수를 보려면 Spector.js가 가장 빠르다.

**오해 4. "printf debug를 셰이더에 넣으면 된다"**
WebGPU/WebGL/OpenGL ES에는 `printf` 자체가 없다. Vulkan은 SPIR-V 확장으로 `debugPrintfEXT`가 있지만 활성화 환경이 제한적. 대부분의 경우 **출력 색 = printf** 라고 생각하는 게 정답.

**오해 5. "모든 픽셀에 같은 값이 나오면 그게 정답"**
픽셀 200만 개 중에 NaN이 1만 개 섞여도 화면은 정상처럼 보일 수 있다. NaN 검출 셰이더(`isnan(x) ? red : original`)를 한 번씩 돌리지 않으면 놓친다.

## ✨ 올바른 이해와 사용

**기본 패턴 1: 변수 → 색**

```wgsl
@fragment
fn fs_main(in: FSIn) -> @location(0) vec4<f32> {
  // 평소 코드는 주석 처리하고:
  // return calculate_lighting(in);

  // 디버그 1: UV를 그대로 색으로
  // return vec4<f32>(in.uv, 0.0, 1.0);

  // 디버그 2: world normal을 색으로 (-1~1 → 0~1)
  // return vec4<f32>(normalize(in.world_normal) * 0.5 + 0.5, 1.0);

  // 디버그 3: N·L만
  let N = normalize(in.world_normal);
  let L = normalize(u.light_pos - in.world_pos);
  let ndotl = dot(N, L);
  return vec4<f32>(vec3<f32>(ndotl * 0.5 + 0.5), 1.0);
}
```

**기본 패턴 2: 조건 → 마커 색**

```wgsl
// LOD 단계를 색으로
let lod = textureNumLevels(my_tex);
let calc_lod = i32(log2(length(dpdx(in.uv) * f32(textureDimensions(my_tex).x))));
if (calc_lod == 0) { return vec4<f32>(1, 0, 0, 1); }  // 빨강
if (calc_lod == 1) { return vec4<f32>(0, 1, 0, 1); }  // 초록
if (calc_lod == 2) { return vec4<f32>(0, 0, 1, 1); }  // 파랑
return vec4<f32>(1, 1, 0, 1);                          // 노랑 (LOD 3+)
```

화면이 빨강/초록/파랑/노랑 영역으로 나뉘면 어디서 어느 mipmap이 쓰이는지 한눈에 보인다.

**기본 패턴 3: NaN/Inf 검출**

```wgsl
let color = my_computation();
if (color.r != color.r) {            // NaN 검출
  return vec4<f32>(1, 0, 1, 1);      // 마젠타 = NaN
}
if (color.r > 1e10) {                 // Inf 근사
  return vec4<f32>(0, 1, 1, 1);      // 시안 = Inf
}
return color;
```

**기본 패턴 4: 좌표 격자**

```wgsl
let grid = step(0.98, fract(in.uv * 10.0));
let lines = max(grid.x, grid.y);
return mix(base_color, vec4<f32>(1,1,0,1), lines);
```

노란 격자가 UV 공간을 보여준다. 텍스처가 늘어지거나 뒤집힌 위치를 잡아내는 데 유용.

**캡처 도구 활용**:

```
Spector.js (WebGL/WebGPU) — Chrome 확장
  → 한 프레임의 모든 드로우콜 캡처
  → 각 드로우콜의 셰이더 / uniform / 텍스처 / 상태 확인
  → 드로우콜 사이 결과 framebuffer를 단계별로 보여줌

RenderDoc (Vulkan/D3D11/D3D12/GL) — 데스크톱
  → 셰이더 입력/출력 픽셀 단위 inspection
  → "Pixel debug" — 특정 픽셀의 셰이더 실행을 step

Xcode GPU Capture (Metal) — Apple 플랫폼
  → iOS/macOS 셰이더 캡처
  → SwiftUI/UIKit이 만든 Core Animation → Metal 호출까지 보임

Nsight Graphics (NVIDIA) — D3D/Vulkan
  → SASS 디스어셈블, warp 점유율 분석
```

## 🔬 내부 동작 원리

**왜 색이 유일한 출력 채널인가**:

```
GPU fragment shader의 출력 슬롯:
  @location(0) → color attachment 0 (보통 화면)
  @location(1) → color attachment 1 (MRT — multiple render targets)
  ...

CPU와 통신할 수 있는 유일한 경로는 framebuffer/render target에 쓰는 것.
storage buffer로 직접 쓸 수도 있지만 (compute shader) 일반 렌더링에서는
색 출력이 사실상 유일.

→ 그래서 모든 디버깅 정보는 "픽셀 색"으로 인코딩해서 read back해야 함.
```

**Spector.js가 캡처하는 것**:

```
프레임 시작:
  draw call #1:
    state: {viewport, depth_test, blend, ...}
    bindings: {uniform_buffer_A, texture_T1, sampler_S1}
    shader: vertex_main + fragment_main
    vertex_buffer_layouts
    → 결과 framebuffer 스냅샷
  draw call #2:
    ...
    → 결과 framebuffer 스냅샷 (누적)
프레임 끝
```

Spector.js는 WebGL/WebGPU API 호출을 가로채(proxy) 모든 인자를 직렬화하고, 각 드로우콜 직후 framebuffer를 PNG로 떠둔다. 그래서 "어디서 화면이 깨졌는지"를 드로우콜 단위로 추적할 수 있다.

**Pixel debug의 원리** (RenderDoc):

```
1) 사용자가 화면에서 픽셀 (x, y) 클릭
2) 도구가 그 픽셀을 만든 마지막 드로우콜을 찾음 (overdraw 중에서 마지막 write)
3) 그 드로우콜의 셰이더를 가상 머신(SPIR-V interpreter)에서
   해당 픽셀의 입력값으로 실행
4) 명령마다 모든 변수 값을 기록 → IDE처럼 step 가능
```

실제 GPU 실행을 그대로 재현하는 게 아니라 IR을 해석하는 거라 부동소수점 결과가 1 ulp 정도 다를 수 있지만, 논리 오류 추적에는 충분하다.

**단계별 출력 비교**:

```
디버그 패스 → 결과
─────────────────────────────────────────────
1. world_pos를 색으로     → 위치가 맞는지
2. world_normal을 색으로  → 노말 방향이 맞는지
3. N·L                  → 라이트 방향이 맞는지
4. (N·L) × albedo        → diffuse만 보기
5. specular only          → highlight 위치/크기
6. 최종                  → 다 합친 결과

이 6단계 중 어디서 결과가 망가지는지가 버그 위치.
```

이게 셰이더 디버깅의 본질적 흐름 — **printf 대신 "각 중간 결과를 한 번씩 화면에 띄워본다"**.

## 💻 실험으로 확인하기

**실험 1. Spector.js 설치 후 캡처**

```
1) Chrome에 Spector.js 확장 설치
2) Three.js / Babylon.js / WebGPU 데모 페이지 열기
3) Spector 카메라 아이콘 → "Capture"
4) 결과 패널:
   - 드로우콜 수
   - 각 드로우콜의 셰이더 코드 (vs + fs)
   - bind된 텍스처 미리보기
   - 직전 framebuffer 상태
```

Three.js 한 장면이 보통 50~200 드로우콜. UI 라이브러리(react-three-fiber)에서 컴포넌트가 어떻게 드로우콜로 분해되는지 보면 추상화 비용이 손에 잡힌다.

**실험 2. UV 격자 띄우기**

위의 `step(0.98, fract(in.uv * 10.0))` 코드를 fragment에 임시로 넣고 모델을 회전시키며 본다. 텍스처 매핑이 한쪽으로 늘어나거나 이음매가 깨지는 게 즉시 보인다.

**실험 3. Normal 시각화로 버그 잡기**

평평한 표면을 그렸는데 라이팅이 이상하다면:
```wgsl
return vec4<f32>(normalize(in.world_normal) * 0.5 + 0.5, 1.0);
```
정상이면 단색(예: 위로 향한 면이면 (0.5, 1.0, 0.5)). 색이 점진적으로 변하면 normal이 보간되며 정규화 안 된 상태, 얼룩덜룩하면 vertex buffer에 noise가 섞임.

**실험 4. Overdraw 시각화**

```wgsl
@fragment
fn fs_main(...) -> @location(0) vec4<f32> {
  return vec4<f32>(0.1, 0.1, 0.1, 0.1);  // 모든 픽셀에 약간씩 누적
}
// blend = additive
```

같은 픽셀을 N번 칠하면 밝기가 N배. 흰색에 가까울수록 overdraw가 심한 영역. UI에서 깊은 위젯 트리가 어떻게 픽셀을 중복 그리는지 보이는 마법의 패스.

**실험 5. NaN poison 추적**

이상하게 한 영역만 검정이면 NaN poison일 수 있다:
```wgsl
if (any(isnan(color.rgb)) || any(isinf(color.rgb))) {
  return vec4<f32>(1, 0, 1, 1);  // 마젠타
}
return color;
```
마젠타 영역이 보이면 NaN 발생 위치. 보통 `normalize(zero)`, `pow(neg, frac)`, `sqrt(neg)`, `0/0` 중 하나.

**실험 6. 픽셀 좌표를 시각화**

```wgsl
let coord = floor(in.position.xy / 100.0);  // 100픽셀 격자
let c = vec3<f32>(fract(coord.x * 0.5), fract(coord.y * 0.5), 0.0);
return vec4<f32>(c, 1.0);
```

`@builtin(position)` 또는 GLSL `gl_FragCoord`가 정말 화면 픽셀 좌표인지 확인.

## ⚡ 성능 임팩트

| 활동 | 비용 |
|---|---|
| 디버그 셰이더 (값을 색으로) | 본 셰이더와 비슷 — 운영용 아님 |
| `isnan` 체크 | 픽셀당 수 cycle |
| Spector.js 캡처 | 캡처 중 fps 1~5로 떨어짐 (정상) |
| RenderDoc 캡처 | 한 프레임 1~5초 직렬화, 평소엔 무료 |
| `debugPrintfEXT` (Vulkan) | warp당 큐에 쓰기, 비쌈, 디버그용만 |

**디버깅 패스의 비용 감각**: 디버깅 패스를 영구히 켜두면 안 된다. 한 패스가 추가될 때마다 1080p 풀스크린이라면 200만 픽셀 × 60fps = 1.2억 회의 fragment 실행이 누적된다. 디버그 빌드/플래그로만 활성.

**캡처 도구의 비용**:
- Spector.js는 모든 WebGL/WebGPU 호출을 직렬화하므로 캡처 중에는 GC 압력이 큼. 평소 30fps였던 데모가 캡처 중 3fps. 정상이다.
- RenderDoc은 한 프레임 캡처 시 텍스처/버퍼 전체를 디스크에 쓴다. 4K 텍스처 50개면 GB 단위.

**UI 프레임워크 디버깅 사례**:
- Flutter: `flutter run --trace-skia`로 셰이더 컴파일 로그.
- Compose: Layout Inspector + Android GPU Inspector로 셰이더 캡처.
- SwiftUI: Xcode → Debug → Capture GPU Frame. SwiftUI가 그린 모든 Metal command가 보임.
- Web: Spector.js (WebGL/WebGPU) 또는 Chrome DevTools Performance의 GPU 트랙.

## 🤔 트레이드오프

- **셰이더에 디버그 패스 코드 남기기 vs 분리**: 남기면 쉽게 토글, 빼면 코드가 깔끔. 보통 `#ifdef DEBUG` 또는 uniform flag로 토글.
- **Pixel debug 정확성 vs 속도**: IR 해석은 빠르지만 부동소수점 정확도가 살짝 다름. GPU에서 실제로 발생한 미세 오차는 추적 못 할 수 있음.
- **printf 셰이더 확장 vs 색 인코딩**: printf는 정확하지만 환경 제약. 색 인코딩은 어디서나 동작.
- **캡처 도구 데스크톱 vs 웹**: Spector.js는 접근성 최고지만 WebGL/WebGPU만. RenderDoc은 강력하지만 환경 세팅 필요.
- **MRT로 여러 디버그 채널 동시 출력**: 깔끔하지만 setup 비용. 보통 한 번에 한 채널씩 보는 게 빠름.

## 📌 핵심 정리

1. 셰이더는 SIMD라 일반 디버거가 없다. **중간값을 색으로 인코딩해 화면에 출력**하는 게 표준 방법론.
2. 출력 채널은 색뿐이지만 NaN/Inf/음수/clamp 때문에 "검정"의 의미가 모호하다. 명시적 시각화(NaN→마젠타 등) 패턴이 필요하다.
3. Spector.js·RenderDoc·Xcode GPU Capture·Nsight Graphics는 모두 **드로우콜 단위 상태 캡처 + 단계별 framebuffer 비교**를 한다. UI 프레임워크 디버깅에도 직접 쓸 수 있다.
4. 단계별 출력(UV → normal → N·L → diffuse → specular → 최종)을 한 패스씩 화면에 띄워 어느 단계에서 깨지는지 격리하는 게 정석적 디버깅 흐름.
5. 디버그 패스도 fragment 셰이더라 픽셀 200만 회 비용이 든다. 운영 빌드에 남기지 말고 토글로 관리.

## 🤔 생각해볼 문제

1. 단일 32비트 부동소수점 채널 하나에 두 개의 디버그 값을 "패킹"해서 출력하고 캡처 후 다시 분리하려면 어떤 인코딩이 가능한가? (힌트: 정수부와 소수부 활용)
2. Spector.js로 React Native Skia 화면을 캡처하면 텍스트 한 줄이 몇 개의 드로우콜로 분해되는가? 같은 텍스트를 두 번 그리면 캐시되어 줄어드는지 확인할 수 있을까?
3. Pixel debug 도구가 "이 검정 픽셀을 만든 마지막 드로우콜"을 찾는다고 했는데, 그 픽셀에 기여한 모든 드로우콜(early-z로 버려진 것 포함)을 추적하려면 추가로 어떤 정보가 캡처되어야 하는가?

---

<div align="center">

[← 이전: 라이팅 기초](./04-lighting-basics.md) | [🏠 홈](../README.md) | [다음: 정점/인덱스 버퍼 →](../buffers-textures-resources/01-vertex-index-buffer.md)

</div>
