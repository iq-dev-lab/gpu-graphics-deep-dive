# Chapter 1.3. 분기 발산(Divergence) — `if`가 비싼 진짜 이유

> **🎯 핵심 질문**: 셰이더의 `if` 한 줄이 왜 워프 전체 성능을 최대 32배 떨어뜨릴 수 있는가? CPU에선 분기 예측이 알아서 해주는데, GPU는 왜 그게 안 되는가?

## 🔍 왜 이게 존재하는가

Chapter 1.2에서 봤듯이, GPU 워프(NVIDIA 32스레드 / AMD 64스레드)는 **단 하나의 명령 포인터(program counter, PC)** 를 공유한다. 32개 스레드가 한 사이클에 같은 명령을 ALU 32개로 동시에 발행하는 것이 GPU 처리량의 핵심 메커니즘이다. 명령 포인터가 하나라는 사실은 곧 다음 명제를 강제한다.

> **워프 안 모든 스레드는 매 순간 같은 명령을 실행해야 한다.**

그런데 셰이더 코드에는 `if`, `for`, `while`이 자유롭게 등장한다. 픽셀마다 재질이 다르고, 일부 픽셀만 그림자 안에 있고, 어떤 정점만 스키닝을 적용한다. 이 자유로운 제어 흐름을 단일 PC 모델로 어떻게 실현할까?

답은 **실행 마스크(execution mask)** 다. 워프 안의 각 레인(lane, 스레드)이 활성/비활성 비트를 갖는다. 분기를 만나면 하드웨어가 양쪽 경로를 **순차적으로** 실행하되, 각 경로에서 해당 스레드만 마스크 ON으로 결과를 쓰게 한다. 즉 `if/else`가 "스레드별 분기"처럼 보이지만 실제로는 "워프가 양쪽을 다 돌고, 안 맞는 레인은 결과를 폐기"하는 구조다.

이 구조의 비용은 명확하다. 워프 32스레드 중 하나만 다른 분기를 타도, 워프 전체가 양쪽 분기를 직렬로 실행한다. 최악의 경우 32-way 발산이면 ALU 활용률이 1/32로 떨어진다.

UI 프레임워크 비유: React Concurrent에서 `useTransition`이 작업을 잘게 나누는 건 "분기 발산"을 막는 패턴과 같다. 같은 화면 영역의 32개 픽셀이 비슷한 코드 경로를 타도록 셰이더를 설계해야 한다.

## 😱 흔한 오해 또는 잘못된 사용

오해: "GPU도 분기 예측이 있겠지", "`if`는 어디나 다 비슷한 비용이겠지", "한 픽셀만 다르니까 큰 영향 없겠지".

다음은 발산을 유발하는 전형적 잘못된 패턴이다.

```wgsl
// 안 좋음 — 픽셀 좌표에 따라 거친 발산
@fragment
fn fs(@location(0) uv : vec2<f32>) -> @location(0) vec4<f32> {
    // 워프 내 인접 픽셀 32개가 서로 다른 재질 ID를 갖는 경우가 흔함
    let materialId = textureLoad(matIdTex, vec2<i32>(uv * 1024.0), 0).r;

    if (materialId == 0u) {
        return shadeWood(uv);          // 200 ALU
    } else if (materialId == 1u) {
        return shadeMetal(uv);         // 150 ALU + 8 texture reads
    } else if (materialId == 2u) {
        return shadeGlass(uv);         // 400 ALU + refraction
    } else if (materialId == 3u) {
        return shadeSkin(uv);          // 600 ALU + SSS
    } else {
        return shadeDefault(uv);
    }
}
```

워프 안 32픽셀이 4종 재질에 골고루 분포하면, 워프는 `shadeWood + shadeMetal + shadeGlass + shadeSkin + shadeDefault`를 **전부** 실행한다. 각 경로에서 25%만 활성. ALU 활용률 ~20%. 픽셀 1개당 평균 350 ALU를 기대했지만 실제로는 ~1350 ALU.

또 다른 흔한 함정: 조기 반환(early return).

```wgsl
// 안 좋음 — early return이 워프를 못 빠져나간다
@fragment
fn fs(@location(0) uv : vec2<f32>) -> @location(0) vec4<f32> {
    let depth = textureLoad(depthTex, vec2<i32>(uv * 1920.0), 0).r;
    if (depth > 0.999) {
        return vec4<f32>(0.0);   // "스카이박스라 일찍 끝"
    }
    return expensiveLighting(uv); // 800 ALU
}
```

스카이박스 픽셀과 지오메트리 픽셀이 한 워프에 섞이면 `expensiveLighting`은 어차피 워프 단위로 실행된다. 스카이 픽셀의 마스크만 OFF이라서 결과를 버릴 뿐, 워프 시간은 그대로다.

## ✨ 올바른 이해와 사용

올바른 멘탈 모델은 두 가지다.

**1. "워프 단위 일관성(warp coherence)"을 설계하라.** 인접한 픽셀 32개가 같은 분기를 타도록 데이터 레이아웃을 짠다. 재질별로 화면을 클러스터링하거나, 별도의 패스로 재질별 픽셀을 따로 처리(deferred shading의 material classification)한다.

**2. 분기 대신 수학으로 표현하라.** 작은 분기는 `select()`, `mix()`, `step()`, `clamp()`로 양쪽을 계산해도 발산보다 싸다.

위의 재질 분기를 다시 쓴다면.

```wgsl
@fragment
fn fs(@location(0) uv : vec2<f32>) -> @location(0) vec4<f32> {
    let materialId = textureLoad(matIdTex, vec2<i32>(uv * 1024.0), 0).r;

    // 통합 BRDF — 분기 없이 파라미터로 표현
    let params = materialLUT[materialId];   // 작은 상수 버퍼
    return shadeUnifiedBRDF(uv, params);     // 모든 픽셀 같은 경로
}
```

또는 정말 분기 비용이 큰 경우엔 화면을 두 패스로 나눈다.

```wgsl
// Pass 1: 스카이 마스크로 일찍 zero 출력 — depth test로 조기 컬링
// Pass 2: 지오메트리 픽셀만 expensiveLighting

// 실제로는 stencil buffer + depth pre-pass로 픽셀 셰이더가 호출되지 않게 함
```

핵심 통찰: **GPU의 `if`는 "분기를 안 타도록 데이터를 정리"하는 게 진짜 최적화다.** 셰이더에서 분기를 옮기는 것이 아니라, CPU나 prepass에서 미리 분류한다.

## 🔬 내부 동작 원리

분기 발산이 일어나는 정확한 메커니즘을 보자. 워프 4스레드(축소 모델)로 단순화한다.

```text
워프 (4 lanes): T0 T1 T2 T3
초기 마스크:     1  1  1  1  (모두 활성)

코드:
  if (cond) {
      A();   // T0, T2만 cond=true
  } else {
      B();   // T1, T3만
  }
  C();

실행 트레이스:
─────────────────────────────────────────
사이클 1:   PC=A, mask=1010, 명령=A();
            T0✓  T1×  T2✓  T3×    ← T1,T3은 ALU 할당받지만 결과 폐기

사이클 2:   PC=B, mask=0101, 명령=B();
            T0×  T1✓  T2×  T3✓    ← T0,T2 결과 폐기

사이클 3:   PC=C, mask=1111, 명령=C();
            T0✓  T1✓  T2✓  T3✓    ← 다시 합류(reconvergence)
─────────────────────────────────────────
총 사이클: 3 (분기 없는 경우 2)
ALU 활용률: (2+2+4) / (4×3) = 8/12 = 66.7%
```

핵심 단계는 다음이다.

1. **마스크 푸시(mask push):** 분기 진입 시 현재 마스크를 스택에 저장. 새 마스크 계산.
2. **양쪽 경로 실행(both-paths execution):** then-블록을 마스크 A로, else-블록을 마스크 B로 순차 실행.
3. **재합류(reconvergence):** 양 경로가 만나는 immediate post-dominator에서 마스크 복원, 양쪽 결과를 가진 워프로 계속.

NVIDIA Volta 이후엔 **독립 스레드 스케줄링(independent thread scheduling)** 이 도입되어, 같은 워프 안에서도 스레드들이 다른 PC를 가질 수 있게 됐다. 하지만 동시 발행은 여전히 같은 PC를 가진 스레드들끼리만 가능하므로, **발산의 비용 자체는 줄지 않는다**. 단지 워프 안에서 데드락이 일어날 위험이 줄었을 뿐이다.

```text
GPU 파이프라인 단계와 분기 발산이 영향을 주는 위치:

CPU draw call
   └─→ Vertex Shader   (정점 워프 — 보통 발산 적음, 정점은 균질)
        └─→ Rasterizer  (고정 함수)
             └─→ Fragment Shader  ← ★ 가장 발산 심함 ★
                  │   (인접 픽셀이 다른 재질/조명/객체일 수 있음)
                  └─→ ROP (블렌딩, 깊이 — 고정 함수)
```

발산이 가장 무서운 곳은 **프래그먼트 셰이더**다. 같은 워프 안에 들어오는 픽셀은 보통 2×2 쿼드들이 모여 만들어지며, 객체 경계, 그림자 경계, 재질 경계에서 자연스럽게 발산한다.

```text
한 워프(32픽셀)가 객체 A와 객체 B의 경계에 걸친 경우:

  A A A A B B B B
  A A A A B B B B    ← 워프 1개가 두 객체에 걸침
  A A A A B B B B    → A 셰이더와 B 셰이더 둘 다 실행
  A A A A B B B B
```

이게 **드로우콜 배칭(batching)** 의 성능 함정이기도 하다. 객체를 합쳐 드로우콜을 줄이면 CPU는 빨라지지만, 워프 발산이 늘면 GPU가 느려진다.

## 💻 실험으로 확인하기

분기 발산을 직접 측정하는 WebGPU 셰이더다. `if (uv.x < threshold)`의 threshold를 0.0 → 0.5 → 1.0으로 바꾸며 GPU 시간을 측정한다.

```html
<canvas id="c" width="1024" height="1024"></canvas>
<input id="t" type="range" min="0" max="100" value="50">
<span id="out"></span>
<script type="module">
const adapter = await navigator.gpu.requestAdapter();
const device  = await adapter.requestDevice({
    requiredFeatures: ['timestamp-query']
});
const canvas  = document.getElementById('c');
const ctx     = canvas.getContext('webgpu');
ctx.configure({ device, format: 'bgra8unorm', alphaMode: 'opaque' });

const shaderCode = `
struct U { threshold : f32 };
@group(0) @binding(0) var<uniform> u : U;

@vertex
fn vs(@builtin(vertex_index) i : u32) -> @builtin(position) vec4<f32> {
    let p = array<vec2<f32>, 3>(
        vec2(-1.0, -1.0), vec2(3.0, -1.0), vec2(-1.0, 3.0));
    return vec4<f32>(p[i], 0.0, 1.0);
}

@fragment
fn fs(@builtin(position) pos : vec4<f32>) -> @location(0) vec4<f32> {
    let uv = pos.xy / 1024.0;
    var c : vec3<f32>;
    // 발산을 의도적으로 발생시키는 분기
    if (uv.x < u.threshold) {
        // "비싼 분기" — 100회 sin/cos
        var v = uv.y;
        for (var k = 0u; k < 100u; k = k + 1u) {
            v = sin(v) + cos(v * 1.3);
        }
        c = vec3<f32>(v, 0.0, 0.0);
    } else {
        // "싼 분기"
        c = vec3<f32>(0.0, uv.y, 0.0);
    }
    return vec4<f32>(c, 1.0);
}`;

const module = device.createShaderModule({ code: shaderCode });
const pipeline = device.createRenderPipeline({
    layout: 'auto',
    vertex:   { module, entryPoint: 'vs' },
    fragment: { module, entryPoint: 'fs', targets: [{ format: 'bgra8unorm' }] },
    primitive: { topology: 'triangle-list' }
});

const ubuf = device.createBuffer({ size: 16, usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST });
const bg   = device.createBindGroup({
    layout: pipeline.getBindGroupLayout(0),
    entries: [{ binding: 0, resource: { buffer: ubuf } }]
});

async function render(threshold) {
    device.queue.writeBuffer(ubuf, 0, new Float32Array([threshold]));
    const t0 = performance.now();
    for (let i = 0; i < 100; i++) {   // 100프레임 평균
        const enc = device.createCommandEncoder();
        const pass = enc.beginRenderPass({
            colorAttachments: [{
                view: ctx.getCurrentTexture().createView(),
                clearValue: { r:0, g:0, b:0, a:1 },
                loadOp: 'clear', storeOp: 'store'
            }]
        });
        pass.setPipeline(pipeline);
        pass.setBindGroup(0, bg);
        pass.draw(3);
        pass.end();
        device.queue.submit([enc.finish()]);
    }
    await device.queue.onSubmittedWorkDone();
    return (performance.now() - t0) / 100;
}

document.getElementById('t').oninput = async (e) => {
    const th = e.target.value / 100;
    const ms = await render(th);
    document.getElementById('out').textContent =
        `threshold=${th.toFixed(2)}, ${ms.toFixed(3)} ms/frame`;
};
</script>
```

**관찰 포인트.** threshold=0.0 (전부 싼 분기) ≈ 0.4ms, threshold=1.0 (전부 비싼 분기) ≈ 3.2ms, **threshold=0.5 (50% 발산)** ≈ 3.4ms로 가장 느리다. "절반만 비싼 작업"인데 100% 비싼 것보다 느린 이유가 바로 워프 발산이다. 양쪽 경로를 모두 실행하기 때문이다.

Chrome DevTools의 Performance 탭에서 GPU 트랙을 켜거나, Spector.js로 캡처하면 프래그먼트 시간이 보인다. 더 정밀한 분석은 NVIDIA Nsight Graphics, RenderDoc, Xcode Metal Debugger의 "warp execution efficiency" 메트릭.

## ⚡ 성능 임팩트

실제 셰이더의 분기 발산 영향(RTX 3070 기준 추정).

| 시나리오 | 워프 효율 | 프레임타임 |
|---|---|---|
| 발산 없음 (단일 분기) | 100% | 4.1 ms |
| 2-way 균등 발산 | 50% | 7.8 ms |
| 4-way 균등 발산 | 25% | 14.2 ms |
| 32-way 극단 발산 | ~3% | 80+ ms |

**실제 게임 사례.** 디퍼드 셰이딩(deferred shading)에서 재질 분기를 그대로 둔 경우 픽셀 셰이딩 6.5ms, 재질 분류(material classification) 후 패스 분리한 경우 3.2ms. 약 2배 차이.

**UI 프레임워크 적용.** Flutter의 Impeller, Compose의 SkSL 셰이더, SwiftUI Metal 셰이더에서도 같은 원칙이 적용된다. 카드 종류별로 다른 그림자 셰이더를 쓰는 화면은, 카드별 패스 분리가 한 셰이더 분기보다 빠를 수 있다. 드로우콜 수가 늘어도 워프 효율이 살아나면 이득.

## 🤔 트레이드오프

분기 제거가 항상 정답은 아니다.

1. **양쪽 다 계산하는 비용이 너무 크면.** 예: `if (depth > 0.999) return zero;` 같은 스카이박스 조기 종료는, 스카이 비율이 압도적이면 stencil/depth pre-pass가 훨씬 낫지만, 작은 영역만 스카이면 그냥 두는 게 낫다.

2. **워프 단위로 일관된 분기(uniform branch).** 모든 32스레드가 같은 결과를 내는 분기는 발산이 없다. uniform buffer를 읽는 분기, 상수 분기는 비용 거의 없음. 컴파일러도 이걸 인식한다.

3. **드라이버 최적화.** 작은 분기는 컴파일러가 `select`로 변환하기도 한다. 모든 `if`가 항상 무서운 건 아니다.

4. **재합류 비용.** 패스를 늘려 발산을 줄이면 드로우콜 수, 메모리 대역폭, CPU 제출 비용이 늘어난다. 모바일에서 패스 추가는 타일러 캐시를 무효화한다.

원칙: **워프 안 일관성이 깨지는 비싼 분기만 잡는다.** 한 픽셀짜리 차이는 무시하고, 객체/재질 경계에서 발생하는 구조적 발산을 잡는다.

## 📌 핵심 정리

- 워프는 단일 PC를 공유 → 분기는 양쪽 경로를 직렬 실행.
- 실행 마스크로 비활성 레인 결과를 폐기, ALU 활용률 ↓.
- 최악 32-way 발산 시 처리량 1/32.
- 발산 제거 = (1) 데이터 레이아웃 정렬, (2) 분기 대신 `select`/`mix`/LUT, (3) 패스 분리.
- 프래그먼트 셰이더가 가장 위험 (객체/재질 경계).
- 분기 자체가 아니라 **워프 내 불일치**가 비용.

## 🤔 생각해볼 문제

**Q1.** 다음 두 코드 중 어느 쪽이 빠를까? 이유는?  
A: `let c = condition ? expensiveA() : expensiveB();`  
B: `let c = mix(expensiveA(), expensiveB(), select(0.0, 1.0, condition));`

해설: 직관적으론 B가 항상 양쪽을 계산하니 느려 보이지만, 워프 발산 상황에선 같다. A도 결국 양쪽을 실행한다. 다만 A의 경우 컴파일러가 분기로 두면 mask push/pop 오버헤드가 추가되고, 양쪽 결과가 짧으면 분기 비용이 더 크다. 실무에선 짧은 식은 B(분기 없음)로 두는 게 일관성 면에서 낫다.

**Q2.** "워프가 같은 객체의 인접 픽셀을 처리한다"는 보장은 어디서 오는가?

해설: 라스터라이저가 삼각형을 픽셀 쿼드(2×2) 단위로 토해내고, 인접 쿼드들이 모여 워프를 채운다. 즉 같은 삼각형 안 픽셀은 같은 워프에 들어갈 가능성이 높다. 그래서 한 큰 메시는 발산이 적고, 작은 객체가 많이 섞이면 발산이 늘어난다. 이게 인스턴싱(instancing)이나 메시 합치기가 성능에 도움이 되는 또 다른 이유다.

**Q3.** Compose의 `if (isDarkMode) DarkButton() else LightButton()`이 셰이더 분기와 본질적으로 다른 이유는?

해설: Compose의 `if`는 **CPU에서** 어느 컴포저블을 트리에 넣을지 결정한다. 그 결과로 만들어진 드로우콜은 픽셀 단위로 동질적이다(다크 버튼은 다크 셰이더만, 라이트 버튼은 라이트 셰이더만 호출). 즉 UI 트리의 분기는 셰이더 발산을 만들지 않는다. 발산이 생기는 건 한 셰이더 안에서 픽셀별로 다른 경로를 타게 만들 때다.

---

<div align="center">

[← 이전: SIMT 실행 모델](./02-simt-warp-wavefront.md) | [🏠 홈](../README.md) | [다음: 메모리 계층과 대역폭 →](./04-memory-hierarchy-bandwidth.md)

</div>
