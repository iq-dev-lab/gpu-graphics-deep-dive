# Chapter 3.1. 셰이더 언어 — GLSL / WGSL 기본

> **🎯 핵심 질문**: 우리가 작성한 셰이더 텍스트는 어떤 경로로 GPU 코어 위에서 실행되는 SIMD 명령이 되며, `uniform`·`attribute`·`varying`은 메모리상 어디에 자리잡는가?

## 🔍 왜 이게 존재하는가

CPU에서 `for (pixel in 1920*1080)` 루프를 돌면 약 200만 번 반복이다. 60fps면 초당 1억 2천만 번. 이걸 CPU 단일 코어로 처리하면 픽셀당 약 8나노초 안에 끝나야 하고, 캐시 미스 한 번이면 게임 끝이다.

GPU는 이 문제를 **"같은 코드 × 다른 데이터(SPMD)"** 모델로 푼다. 셰이더(shader)는 그 "같은 코드"의 정의다. 즉 셰이더는 그래픽스 API가 GPU에게 "이 작은 함수를 모든 정점/모든 픽셀에 대해 실행해줘"라고 넘기는 **커널(kernel)** 이다.

따라서 셰이더 언어가 따로 존재하는 이유는 명확하다.
- GPU 아키텍처(SIMD wave/warp)에 맞는 제약을 강제해야 한다 (재귀 금지, 동적 할당 금지, 분기 페널티가 큼).
- 메모리 계층이 CPU와 다르다 (register file, shared memory, texture cache, uniform buffer가 별도로 존재).
- 컴파일이 **두 단계**다. 사람이 작성한 GLSL/WGSL → 중간 표현(SPIR-V/DXIL) → 드라이버가 다시 GPU ISA(NVIDIA SASS, AMD GCN/RDNA 등)로 컴파일.

React/Compose/SwiftUI는 이 셰이더를 직접 작성하지 않는다. 대신 Skia/Impeller/Core Animation이 도형·텍스트·이미지 종류마다 미리 만들어 둔 셰이더를 골라 쓴다. 우리가 "둥근 모서리 + 그림자 + blur"를 한 줄 추가하면 그 뒤에서 셰이더 한두 개가 새로 컴파일되거나 캐시에서 로드된다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1. "셰이더는 GPU에 바로 올라가는 어셈블리다"**
아니다. 우리가 넘긴 GLSL/WGSL 텍스트는 **앱 실행 중에** 드라이버가 컴파일한다. 그래서 첫 사용 시 "shader compilation stutter"가 생긴다. Unity·Unreal 게임이 첫 로딩 때 멈추는 이유다.

**오해 2. "`uniform`이랑 `attribute`는 그냥 변수 종류 표기"**
아니다. 각각이 **다른 메모리 영역**을 가리킨다. uniform은 드로우콜 동안 상수인 작은 버퍼(uniform buffer / constant buffer, 보통 64KB 이하), attribute는 정점마다 다른 값(vertex buffer에서 읽음), varying은 정점 셰이더 → 프래그먼트 셰이더로 **래스터라이저가 보간한 값**이다.

**오해 3. "WGSL은 GLSL의 이름만 다른 버전"**
문법은 비슷해 보여도 모델이 다르다. WGSL은 `@group(0) @binding(2)` 같은 **명시적 바인딩**을 강제한다. GLSL의 `layout(binding=2)` 옵션을 의무화한 셈이다. 또 WGSL은 정수 오버플로 등 미정의 동작을 GLSL보다 훨씬 좁혀놨다 — 브라우저에서 돌리려면 보안상 그래야 한다.

**오해 4. "if문 하나쯤 추가해도 괜찮다"**
GPU는 32~64개 픽셀이 한 묶음(warp/wave)으로 같은 명령을 실행한다. 묶음 안에서 분기가 갈리면 양쪽 분기를 **모두** 실행하고 결과만 마스킹한다(divergent branch). 한 줄 if가 셰이더 비용을 두 배로 만든다.

## ✨ 올바른 이해와 사용

셰이더 언어를 **"제약된 C에 GPU 메모리 영역 키워드를 더한 DSL"** 로 보면 정리가 쉽다.

WGSL 최소 예제 — 정점 셰이더와 프래그먼트 셰이더가 한 파일에 있다.

```wgsl
// === Uniforms: 드로우콜 동안 상수, 모든 정점/픽셀이 공유 ===
struct Uniforms {
  mvp: mat4x4<f32>,
  tint: vec4<f32>,
};
@group(0) @binding(0) var<uniform> u: Uniforms;

// === Vertex 입력: 정점마다 다른 값 (attribute) ===
struct VSIn {
  @location(0) position: vec3<f32>,
  @location(1) uv: vec2<f32>,
};

// === Vertex → Fragment 사이 보간 값 (varying) ===
struct VSOut {
  @builtin(position) clip_pos: vec4<f32>,
  @location(0) uv: vec2<f32>,
};

@vertex
fn vs_main(in: VSIn) -> VSOut {
  var out: VSOut;
  out.clip_pos = u.mvp * vec4<f32>(in.position, 1.0);
  out.uv = in.uv;
  return out;
}

@fragment
fn fs_main(in: VSOut) -> @location(0) vec4<f32> {
  // 이 함수가 픽셀마다 한 번씩 호출된다.
  // 1920×1080이면 한 프레임에 약 200만 번.
  return vec4<f32>(in.uv, 0.0, 1.0) * u.tint;
}
```

같은 것을 GLSL(OpenGL ES 3.x)로 쓰면 이런 모양.

```glsl
// vertex shader
#version 300 es
layout(location=0) in vec3 a_position;   // attribute
layout(location=1) in vec2 a_uv;
uniform mat4 u_mvp;                       // uniform
out vec2 v_uv;                            // varying (out → fragment의 in)
void main() {
  gl_Position = u_mvp * vec4(a_position, 1.0);
  v_uv = a_uv;
}

// fragment shader
#version 300 es
precision mediump float;
in vec2 v_uv;
uniform vec4 u_tint;
out vec4 fragColor;
void main() {
  fragColor = vec4(v_uv, 0.0, 1.0) * u_tint;
}
```

차이 요약.

| 개념 | GLSL | WGSL |
|---|---|---|
| 정점 입력 | `layout(location=0) in vec3` | `@location(0) position: vec3<f32>` |
| 상수 버퍼 | `uniform mat4 u_mvp;` | `@group(0) @binding(0) var<uniform>` |
| 진입점 | `void main()` (스테이지별 파일) | `@vertex fn vs_main`, `@fragment fn fs_main` (한 파일 OK) |
| 클립 좌표 | `gl_Position` | `@builtin(position)` |
| 정밀도 | `precision mediump float;` 필요 | `f32`/`f16` 타입으로 명시 |
| 컴파일러가 보장하는 안전성 | 느슨 | 강함 (브라우저 보안 모델) |

## 🔬 내부 동작 원리

작성한 셰이더가 GPU 코어 위 명령으로 가는 경로는 4단계다.

```
┌────────────────────────────────────────────────────────────────────┐
│ 1) 소스 (사람)                                                      │
│    "shader.wgsl" 또는 "frag.glsl"                                  │
└────────────┬───────────────────────────────────────────────────────┘
             │ tint / glslang / Naga
             ▼
┌────────────────────────────────────────────────────────────────────┐
│ 2) IR (중간 표현)                                                   │
│    SPIR-V (Vulkan/WebGPU) 또는 DXIL (D3D12) 또는 MSL (Metal)        │
│    - 스택 머신 형태의 이진 표현                                       │
│    - 플랫폼 독립, 사전 검증 가능                                      │
└────────────┬───────────────────────────────────────────────────────┘
             │ 그래픽 드라이버 (NVIDIA / AMD / Apple)
             ▼
┌────────────────────────────────────────────────────────────────────┐
│ 3) GPU ISA (네이티브)                                                │
│    NVIDIA SASS, AMD RDNA, Apple AGX, Adreno 등                     │
│    - register allocation, scheduling                              │
│    - 이 단계에서 "shader compilation stutter" 발생                  │
└────────────┬───────────────────────────────────────────────────────┘
             │ 파이프라인 캐시 (디스크 또는 메모리)
             ▼
┌────────────────────────────────────────────────────────────────────┐
│ 4) GPU 코어에서 실행                                                │
│    SM(NVIDIA) / CU(AMD) / Shader Core가 warp/wave 단위로 SIMD 실행 │
└────────────────────────────────────────────────────────────────────┘
```

**메모리 영역**도 명확히 분리되어 있다.

```
GPU 메모리 계층 (셰이더 시점)
─────────────────────────────────────────────────────────
[Register]      매우 빠름, 함수 안 로컬 변수
[Shared/LDS]    workgroup 안에서 공유, 컴퓨트 셰이더용
[Uniform/CB]    드로우콜 상수, 작고 빠른 캐시 (~64KB)
[Storage/SSBO]  큰 읽기/쓰기 버퍼, 캐시 미스 가능
[Texture]       전용 캐시 + 샘플링 하드웨어 경유
[Vertex Buffer] attribute 데이터 소스
```

`uniform`은 모든 정점/픽셀이 **같은 값**을 읽으므로 GPU가 한 번 캐시에 올려두고 거의 공짜다. `attribute`는 정점마다 인덱스로 vertex buffer에서 fetch한다. `varying`은 메모리가 아니라 **래스터라이저 하드웨어**가 정점 셋의 출력값을 픽셀 무게중심 좌표(barycentric)로 보간해 전달한다 — 그래서 varying을 늘리면 보간 비용도 늘어난다.

WGSL의 `@group(0) @binding(2)`는 디스크립터 슬롯이다. CPU가 드로우콜 전에 "이 슬롯에 이 버퍼 묶음을 꽂는다"고 알려주고, 셰이더는 그 슬롯의 데이터를 본다. GLSL은 historically 이름으로 찾았지만, 현대 GPU는 결국 슬롯 인덱스로 동작한다.

## 💻 실험으로 확인하기

**실험 1. SPIR-V를 직접 보기**

```bash
# WGSL → SPIR-V
naga shader.wgsl shader.spv

# GLSL → SPIR-V
glslangValidator -V frag.glsl -o frag.spv

# SPIR-V 역어셈블해서 보기
spirv-dis frag.spv
```

`OpLoad`, `OpFMul`, `OpStore` 같은 명령이 보인다. 우리가 쓴 `*`, `+` 한 줄이 몇 개의 IR 명령으로 풀리는지 확인할 수 있다.

**실험 2. 드라이버가 실제로 만든 코드 보기 (NVIDIA)**

```bash
# NVIDIA Nsight Graphics에서 셰이더 디스어셈블
# Shader Profiler → SASS 탭
# OR
nvdisasm shader.cubin
```

`FFMA` (fused multiply-add) 같은 실제 GPU 명령이 보인다. 셰이더 한 줄 `a*b+c`가 `FFMA` 한 개로 합쳐지는 걸 확인하면 GPU가 곱셈+덧셈을 같은 사이클에 한다는 게 손에 잡힌다.

**실험 3. 셰이더 컴파일 스터터 측정**

WebGPU에서:

```javascript
console.time('shader-compile');
const module = device.createShaderModule({ code: wgslSource });
const pipeline = await device.createRenderPipelineAsync({ /* ... */ });
console.timeEnd('shader-compile');
```

복잡한 PBR 셰이더는 수십~수백 ms가 걸린다. Flutter Impeller가 등장한 이유 중 하나다 — Skia가 런타임에 셰이더를 만들면서 첫 프레임에 스터터가 났다.

## ⚡ 성능 임팩트

| 작업 | 대략적 비용 (1080p 60fps 기준) |
|---|---|
| fragment shader 한 줄 추가 (간단한 곱셈) | 픽셀당 1~2 cycle × 200만 픽셀 × 60fps |
| `if` 분기 (divergent) | 양쪽 코드 둘 다 실행, 최악 2배 |
| uniform 읽기 | 거의 공짜 (캐시 적중) |
| texture sample 1회 | 수십~수백 cycle (메모리 대기) |
| `discard`/early-z 실패 | 픽셀 셰이더가 통째로 실행됨 |

**"한 줄이 200만 번"의 감각**: 1080p 풀스크린 셰이더에서 `sin(x)` 한 번을 추가하면, 60fps 기준 초당 약 1.2억 회의 sin 계산이다. 모바일 GPU의 transcendental 유닛은 이걸 ALU보다 4~16배 느리게 한다. UI에서 둥근 모서리 안티앨리어싱 한 줄로 끝낼 걸 노이즈 함수로 표현하면 GPU가 비명을 지른다.

**Skia/Impeller 사례**: Skia는 그릴 도형마다 셰이더를 합성한다(`SkSL` → 백엔드). 새 효과가 처음 등장하면 컴파일이 일어난다. Impeller는 빌드 타임에 모든 셰이더를 미리 컴파일해서 이 스터터를 없앤다 — 대신 바이너리가 커진다.

## 🤔 트레이드오프

- **WGSL의 엄격함 vs GLSL의 자유로움**: WGSL은 분기/오버플로/uninitialized read를 엄격히 막아 보안과 이식성을 얻지만, 일부 최적화 트릭(예: undefined 값을 활용한 빠른 셰이더)을 못 쓴다.
- **사전 컴파일 vs 런타임 컴파일**: 사전 컴파일(Impeller, D3D12 PSO precompile)은 스터터가 없지만 디스크 용량과 빌드 시간이 든다. 런타임 컴파일은 유연하지만 첫 사용 시 멈춤이 보장된다.
- **uniform 많이 vs 적게**: uniform 버퍼를 잘게 쪼개면 갱신 단위가 작아져 좋지만, 디스크립터 슬롯 한도와 bind 비용에 부딪힌다.
- **fragment에 로직 vs vertex에 로직**: vertex는 정점 수(보통 수천~수만), fragment는 픽셀 수(수백만). vertex로 옮길 수 있는 계산은 옮기는 게 거의 항상 이득이지만, 보간 오차가 생길 수 있다.

## 📌 핵심 정리

1. 셰이더는 GPU에서 "같은 코드 × 다른 데이터" 모델로 실행되는 작은 함수다. 한 줄이 정점당/픽셀당 한 번씩 실행된다.
2. GLSL/WGSL 소스 → SPIR-V/DXIL/MSL IR → GPU ISA 의 **두 단계 컴파일**을 거친다. 두 번째 단계는 보통 런타임에 일어나 스터터를 만든다.
3. `uniform`은 드로우콜 상수(빠른 캐시), `attribute`는 정점별 입력(vertex buffer), `varying`은 래스터라이저가 보간해주는 정점→픽셀 데이터다 — **각각 다른 하드웨어 경로**다.
4. WGSL은 `@group/@binding`으로 슬롯을 명시하고 안전성을 강제한다. GLSL의 `layout(binding=)`을 의무화한 셈이다.
5. fragment 셰이더 한 줄은 1080p에서 초당 1억 회 이상 실행된다. "한 줄 추가"의 비용 감각을 항상 유지해야 한다.

## 🤔 생각해볼 문제

1. WebGPU가 SPIR-V를 그대로 받지 않고 WGSL이라는 새 언어를 만든 이유는? (보안, 결정성, 표준화 정치 모두 답이 된다.)
2. Flutter Impeller가 셰이더를 사전 컴파일하는 대가는 정확히 무엇이며, Skia처럼 런타임 합성하는 방식이 다시 유리해지는 경우가 있을까?
3. fragment 셰이더에 `if (uv.x > 0.5)`를 넣었을 때 같은 warp 안의 픽셀들이 모두 같은 분기로 갈 수 있는 케이스(divergent 아닌 케이스)를 설계해보자.

---

<div align="center">

[← 이전: 출력 병합](../graphics-pipeline/06-output-merger.md) | [🏠 홈](../README.md) | [다음: 좌표계와 변환 →](./02-coordinate-systems-mvp.md)

</div>
