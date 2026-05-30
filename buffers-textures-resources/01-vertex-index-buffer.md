# Chapter 4.1. 정점 / 인덱스 버퍼

> **🎯 핵심 질문**: 큐브 하나를 그릴 때 정점이 8개면 충분한데, 왜 36개의 인덱스를 보내야 할까? 그리고 정점 속성(position, normal, uv)을 한 배열에 묶을지(interleaved) 따로 둘지(separate)에 따라 GPU 캐시 적중률이 왜 달라지는가?

## 🔍 왜 이게 존재하는가

GPU가 화면에 무언가를 그리려면 가장 먼저 "이 점들이 삼각형을 이룬다"는 사실을 알아야 한다. 이 정보를 매 프레임 CPU에서 새로 전송한다면, PCIe 버스(약 16~32GB/s)는 곧 병목이 된다. 그래서 GPU는 **정점 데이터를 자체 VRAM에 미리 올려두는 영구 저장소**가 필요하다. 이것이 **정점 버퍼(Vertex Buffer Object, VBO)**다.

문제는 여기서 끝나지 않는다. 입방체(cube)는 꼭짓점이 물리적으로 8개지만, 6면 × 2삼각형 × 3정점 = **36개의 정점**을 나열해야 그릴 수 있다. 같은 좌표가 4~5번씩 중복된다. 100만 폴리곤 모델이라면 중복 메모리만 수십 MB다. 이 낭비를 줄이기 위해 **인덱스 버퍼(Index Buffer Object, IBO 또는 Element Buffer)**가 존재한다. 정점은 8개만 저장하고, "0번-1번-2번 정점으로 삼각형 그려라" 같은 인덱스 36개로 참조한다.

UI 프레임워크 관점에서 보면 Flutter의 Skia, 브라우저의 합성기(compositor)는 사각형(quad) 하나를 그릴 때마다 **4개 정점 + 6개 인덱스**를 보낸다. 텍스트 한 글자, 박스 하나가 모두 이런 단위로 GPU에 도달한다. 즉, 정점/인덱스 버퍼는 모든 2D UI의 가장 밑바닥에 깔린 자료구조다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "정점 버퍼는 그냥 좌표 배열이지."**
좌표만이 아니다. 한 정점에는 보통 position(12B), normal(12B), uv(8B), color(16B), tangent(12B) 같은 여러 속성이 붙는다. 정점 하나가 60바이트가 넘는 일은 흔하다. 정점 100만 개면 60MB.

**오해 2: "매 프레임 buffer를 새로 만들면 되겠지."**
`createBuffer()`는 VRAM 할당 + 메모리 매핑 + 드라이버 추적을 동반한다. 60fps 환경에서 매 프레임 새 버퍼를 만들면 GC와 동기화 stall로 프레임이 무너진다. 정적 메쉬는 **한 번만 업로드**, 동적 메쉬는 **링 버퍼(ring buffer)**로 재사용해야 한다.

**오해 3: "인덱스 버퍼는 무조건 16비트가 작으니까 좋다."**
정점이 65,536개를 넘으면 16비트로는 인덱스를 표현할 수 없다. 그렇다고 무조건 32비트를 쓰면 인덱스 메모리가 2배가 된다. WebGPU는 `uint16`과 `uint32`를 지원하고, 정점 수에 맞게 선택해야 한다.

**오해 4: "interleaved든 separate든 결과는 같으니 상관없다."**
GPU는 정점 셰이더 호출 시 한 정점에 필요한 모든 속성을 **L1/L2 캐시 라인(보통 64~128B)** 단위로 로드한다. 레이아웃에 따라 캐시 적중률이 2~3배 차이날 수 있다.

## ✨ 올바른 이해와 사용

### Interleaved 레이아웃 (AoS, Array of Structures)

한 정점의 모든 속성이 메모리상 연속된 블록에 모여 있다.

```
바이트 오프셋:  0    12   24   32   (한 정점 = 32B)
정점 0:        [pos][nrm][uv]
정점 1:        [pos][nrm][uv]
정점 2:        [pos][nrm][uv]
```

정점 셰이더가 정점 0을 처리할 때 32B 한 번 로드로 모든 속성이 캐시에 들어온다. **모든 속성을 다 쓰는 일반 렌더링 패스에 유리**하다.

### Separate 레이아웃 (SoA, Structure of Arrays)

같은 종류 속성끼리 묶인다.

```
positions: [p0][p1][p2][p3]...   (연속된 큰 배열)
normals:   [n0][n1][n2][n3]...
uvs:       [u0][u1][u2][u3]...
```

**섀도우 패스처럼 position만 필요한 경우** 다른 속성을 전혀 읽지 않으므로 대역폭이 절약된다. 깊이만 그리는 z-prepass, 그림자 맵 생성에서 흔하다.

### WebGPU 정점 레이아웃 정의

```js
const vertexLayout = {
  arrayStride: 32, // 한 정점의 총 바이트 수
  attributes: [
    { shaderLocation: 0, offset: 0,  format: 'float32x3' }, // position
    { shaderLocation: 1, offset: 12, format: 'float32x3' }, // normal
    { shaderLocation: 2, offset: 24, format: 'float32x2' }, // uv
  ],
};
```

`arrayStride`가 곧 정점 간격이다. `offset`이 한 정점 내 속성 시작 위치다.

### 인덱스 버퍼로 정점 재사용

```js
// 큐브의 정점 8개
const positions = new Float32Array(8 * 3); // 96B
// 36개 인덱스 (16비트)
const indices = new Uint16Array([
  0,1,2, 2,3,0,  // 앞면
  // ... 5면 더
]);                                          // 72B
device.queue.writeBuffer(indexBuffer, 0, indices);
pass.drawIndexed(36);
```

정점이 96B + 인덱스 72B = 168B. 인덱스 없이 36개 정점을 모두 펼치면 36 × 12B = 432B. **2.6배 절약**이며 정점이 많을수록 비율이 커진다.

## 🔬 내부 동작 원리

### Vertex Pulling vs Fixed-Function Input Assembly

전통적인 GPU 파이프라인은 **Input Assembly(IA)** 단계가 인덱스 버퍼를 읽어 정점 인덱스를 만들고, VBO에서 해당 정점 속성을 끌어와 vertex shader 입력으로 던진다. 이 IA는 하드웨어 고정 회로다.

내부적으로 GPU는 **post-transform vertex cache (PTVC)**라는 16~32개 슬롯의 작은 캐시를 가진다. 같은 인덱스의 정점이 다시 나오면 셰이더를 다시 돌리지 않고 캐시 결과를 재사용한다. 그래서 인덱스 순서를 **공간 지역성(spatial locality)** 있게 정렬하면 (예: Forsyth 알고리즘) 셰이더 호출이 2~3배 줄어든다. 이를 **vertex cache optimization**이라 부른다.

### 캐시 라인과 Interleaved의 이점

GPU 메모리 시스템은 **memory transaction** 단위가 보통 32B 또는 128B다. interleaved 정점이 32B면 한 트랜잭션으로 한 정점이 다 들어온다. separate 레이아웃에서 모든 속성을 쓰려면 정점마다 3개 메모리 트랜잭션이 필요하다.

```
Interleaved (한 트랜잭션 = 32B = 정점 1개):
[pos|nrm|uv] → 셰이더 즉시 시작 가능

Separate (세 트랜잭션 필요):
[pos pos pos pos...] ← 32B 한 번
[nrm nrm nrm nrm...] ← 32B 한 번
[uv  uv  uv  uv ...] ← 32B 한 번
→ 세 곳에서 데이터 도착 대기
```

다만 **wavefront/warp 단위(32~64 정점 동시 처리)**로 보면 separate 레이아웃이 오히려 SIMD에 유리한 경우도 있다. 32정점의 position만 연속 128B 한 줄에 들어오기 때문이다.

### 정점 셰이더 비용 vs 대역폭 비용

정점 셰이더가 단순하면 (예: position 변환만) 메모리 대역폭이 병목이다 → **separate + 필요한 속성만**.
정점 셰이더가 복잡하면 (예: skinning, morph target) 연산이 병목이다 → 인덱스 정렬로 PTVC 적중률 올리기.

## 💻 실험으로 확인하기

### 실험 1: 인덱스 버퍼 유무 비교

같은 큐브를 `draw(36)`과 `drawIndexed(36)`으로 그려보자.

```js
// A: 인덱스 없이 36 정점 펼침
const verticesFull = new Float32Array(36 * 8); // pos+nrm+uv = 32B*36

// B: 정점 24개 + 인덱스 36개
const verticesIdx = new Float32Array(24 * 8);
const indices = new Uint16Array(36);
```

10,000개 큐브를 인스턴싱으로 그리면 VRAM 사용량이 약 1.5배 차이난다. 모바일 GPU(타일 기반)에서는 대역폭 차이로 프레임 타임이 10~20% 변한다.

### 실험 2: Interleaved vs Separate 캐시 적중률

Chrome DevTools `Performance` 탭에서 GPU memory bandwidth를 보거나, RenderDoc에서 vertex memory read 카운터를 비교한다. **모든 속성 사용**: interleaved 우위. **position만 사용(섀도우)**: separate 우위.

### 실험 3: 정점 캐시 최적화

meshoptimizer 라이브러리의 `meshopt_optimizeVertexCache`로 인덱스를 재정렬한 모델과 원본을 비교하면, 정점 셰이더 호출 수가 30~50% 감소한다.

## ⚡ 성능 임팩트

| 항목 | Naive | 최적화 | 개선 |
|---|---|---|---|
| 100만 폴리곤 메쉬 메모리 | 60MB (정점 펼침) | 24MB (IBO 사용) | 2.5× |
| 정점 셰이더 호출 (캐시 미정렬) | 1,000,000회 | 450,000회 | 2.2× |
| Interleaved 대역폭 (전체 속성 사용) | 100% | 100% | - |
| Separate 대역폭 (position만) | 33% | - | 3× |
| 매 프레임 새 버퍼 생성 | 8ms stall | 0.2ms (재사용) | 40× |

UI 관점에서는 한 화면의 모든 사각형을 **하나의 큰 dynamic VBO**에 묶어서 매 프레임 일부만 업데이트하는 식으로 처리한다. Skia가 텍스트 한 줄을 그릴 때 글리프 quad 수십 개를 모아 단일 drawIndexed 호출로 보낸다.

## 🤔 트레이드오프

**Static vs Dynamic 버퍼**
- Static (`GPUBufferUsage.COPY_DST | VERTEX`): 한 번 업로드, 영원히 재사용. 3D 모델, 폰트 메쉬.
- Dynamic (writeBuffer 매 프레임): UI, 파티클. 링 버퍼로 fence 충돌 방지 필요.

**Interleaved vs Separate**
- Interleaved: 일반 렌더링에 유리, 메모리 단순.
- Separate: 다중 패스(섀도우+컬러)에서 패스별 필요 속성만 읽음. 메모리 관리 복잡.

**16-bit vs 32-bit Index**
- 16-bit: 인덱스 메모리 절반. 정점 65,536 이하 메쉬에 사용.
- 32-bit: 큰 메쉬에 필수. 메모리 2배, 인덱스 대역폭 증가.

**인덱스 사용 vs 비사용**
- 인덱스 사용: 메모리 절감, PTVC 활용. 정점이 공유될 때 (대부분의 메쉬).
- 인덱스 비사용 (drawArrays): 절차적 생성, 풀스크린 삼각형(3정점)처럼 공유 없는 경우.

## 📌 핵심 정리

- **VBO는 정점 속성을 VRAM에 영구 저장**, IBO는 같은 정점을 여러 번 참조해 메모리·셰이더 호출을 절감한다.
- Interleaved(AoS)는 모든 속성을 쓰는 패스에서 캐시 라인 한 번에 다 들어와 유리하다.
- Separate(SoA)는 일부 속성만 쓰는 패스(섀도우, depth prepass)에서 대역폭이 절감된다.
- **Post-Transform Vertex Cache**는 인덱스 순서에 따라 정점 셰이더 호출 수를 결정한다 → 메쉬 최적화 필수.
- Static 버퍼는 한 번만 올리고, dynamic 버퍼는 링 버퍼로 재사용해야 fence stall이 사라진다.
- UI 프레임워크는 사각형들을 큰 dynamic VBO에 누적해 단일 draw call로 묶는다.

## 🤔 생각해볼 문제

1. 60fps에서 한 정점 셰이더 호출이 평균 50ns 걸린다고 가정할 때, PTVC 최적화로 호출 수를 50% 줄이면 100만 정점 메쉬에서 절약되는 시간은? GPU 코어 수를 고려하면 실제 체감 차이는 어느 정도일까?
2. UI 프레임워크가 매 프레임 사각형 1000개를 다시 그릴 때, static VBO 1000개 vs 하나의 dynamic VBO에 모두 누적하는 것 중 어느 쪽이 빠를까? 어떤 비용이 지배적인가?
3. Mobile GPU(Mali, Adreno)는 타일 기반 렌더링을 한다. interleaved 레이아웃이 데스크톱 GPU와 다르게 동작할 가능성이 있는 지점은 어디일까?

---

<div align="center">

[← 이전: 셰이더 디버깅](../shader-programming/05-shader-debugging.md) | [🏠 홈](../README.md) | [다음: 유니폼/스토리지 버퍼 →](./02-uniform-storage-buffer.md)

</div>
