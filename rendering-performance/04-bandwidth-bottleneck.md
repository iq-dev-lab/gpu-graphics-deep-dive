# Chapter 6.4. 대역폭 병목 — 텍스처·프레임버퍼 트래픽

> **🎯 핵심 질문**: 셰이더는 빠른데 왜 GPU 시간이 늘어나는가? 그리고 왜 같은 코드가 4K에서는 60fps를 못 내는가?

## 🔍 왜 이게 존재하는가

GPU는 흔히 "계산 머신"으로 묘사되지만, 실제로 현대 GPU의 병목은 **메모리 대역폭**인 경우가 더 많다. 셰이더 ALU는 초당 수 TFLOPS를 처리할 수 있지만, VRAM(또는 시스템 메모리)에서 데이터를 끌어오는 속도는 그보다 훨씬 느리다. 픽셀 하나를 만들기 위해 텍스처 4장에서 16바이트씩 읽고, 깊이 버퍼·스텐실 버퍼를 읽고, 프레임버퍼에 쓰면, **계산보다 메모리 이동이 시간을 다 잡아먹는다**.

해상도가 2K → 4K로 늘면 픽셀 수는 4배가 되고, 텍스처·프레임버퍼 트래픽도 4배가 된다. 셰이더가 같아도 GPU 시간이 거의 4배 늘어나는 이유다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "셰이더가 짧으면 빠르다."** 코드가 짧아도 텍스처 페치가 많으면 메모리 대역폭에 묶인다. 1줄짜리 `texture2D(blur)`가 100줄짜리 산술 셰이더보다 느릴 수 있다.

**오해 2: "큰 텍스처는 메모리만 차지한다."** 메모리뿐 아니라 **샘플링할 때마다 캐시 미스가 늘어** 대역폭을 잡아먹는다.

**오해 3: "mipmap은 화질용이다."** Mipmap은 **대역폭 절감 도구**다. 멀리 있는 텍스처에 원본 4K를 샘플링하면 인접 픽셀이 텍스처 캐시를 못 살리고 매번 miss. 작은 mip 레벨은 캐시 효율을 극적으로 높인다.

**오해 4: "모바일 GPU도 데스크톱처럼 동작한다."** 모바일 TBDR은 **타일 메모리(on-chip SRAM)**에서 작업한 뒤 시스템 메모리로 복사한다. 대역폭 절감 구조가 근본적으로 다르고, 그걸 이해해야 모바일 최적화가 가능하다.

## ✨ 올바른 이해와 사용

대역폭을 줄이는 4대 전략:

1. **해상도 낮추기**: 풀스크린 효과는 1/2 또는 1/4 해상도 오프스크린에 그린 뒤 업스케일. 게임의 dynamic resolution, FSR/DLSS의 기본 원리.
2. **텍스처 압축**: 데스크톱 BC1~BC7, 모바일 ETC2/ASTC. 원본 RGBA8(4MB/1MP) → ASTC 4×4(1MB/1MP). **대역폭 1/4**.
3. **Mipmap 강제 활용**: `gl.generateMipmap()` 또는 미리 생성. 텍스처 최소화 필터를 `LINEAR_MIPMAP_LINEAR`로.
4. **TBDR 친화 패턴 쓰기**: 같은 타일 안에서 read-modify-write 패턴을 피하고, 색상/깊이를 한 번에 clear & set.

```javascript
// 좋지 않은 패턴: 풀스크린 가우시안 블러를 원본 해상도로
const bigTex = device.createTexture({ size: [3840, 2160], format: 'rgba16float' });
// 4K * 16바이트 = 130MB 트래픽

// 좋은 패턴: 1/4 해상도 ping-pong
const blurTex = device.createTexture({ size: [960, 540], format: 'rgba16float' });
// 540p * 16바이트 = 8MB 트래픽, 16배 절감
```

## 🔬 내부 동작 원리

GPU 메모리 계층(데스크톱 디스크리트 GPU 기준):

```
ALU/Register file (수십 TB/s)
└─ L1 cache / shared memory (~5 TB/s)
   └─ L2 cache (~2 TB/s)
      └─ VRAM/HBM (500GB~1TB/s)
         └─ PCIe (16~64 GB/s)
            └─ 시스템 RAM
```

모바일 통합 메모리 시스템(unified memory)에서는 GPU와 CPU가 같은 LPDDR를 공유. 대역폭이 100~200GB/s 수준이고, **이마저 CPU와 나눠 쓴다**. 그래서 모바일은 **메모리 트래픽 자체를 줄여야** 한다.

TBDR 흐름:

```
1. Vertex shading: 모든 정점 변환, 화면을 32x32 타일로 비닝
2. 타일별로:
   a. 타일 메모리(SRAM)에 색·깊이 버퍼 할당
   b. 그 타일에 닿는 모든 fragment 처리 (alpha 가림 빠르게 해석)
   c. 셰이더 결과는 on-chip 메모리에서 read-modify-write
   d. 타일 완료 후 시스템 메모리로 한 번 복사 (resolve)
3. 모든 타일 끝나면 프레임 완성
```

이 구조 덕분에 깊이/스텐실/MSAA 버퍼는 **시스템 메모리에 쓰이지 않는다**(`storeOp: 'discard'` 사용 시). 데스크톱 IMR(Immediate Mode Rendering)에서는 매 픽셀마다 VRAM read/write가 일어나는 것과 대조적.

**해상도별 대역폭 추정**(RGBA8 + depth24, 60fps):

| 해상도 | 프레임당 바이트 | 60fps 트래픽 |
|----|----|----|
| 720p (1.3MP) | 9.4 MB | 0.56 GB/s |
| 1080p (2.1MP) | 14.6 MB | 0.87 GB/s |
| 1440p (3.7MP) | 26.0 MB | 1.56 GB/s |
| 4K (8.3MP) | 58.4 MB | 3.50 GB/s |

이건 단순 단일 패스. 그림자 맵, post-processing, blur가 추가되면 **10배 이상으로 늘어난다**.

## 💻 실험으로 확인하기

**실험 1: 해상도 스케일링** — 윈도우 크기를 그대로 두고 내부 렌더 해상도만 1/2로 줄여본다.

```javascript
canvas.width = window.innerWidth / 2;
canvas.height = window.innerHeight / 2;
canvas.style.width = window.innerWidth + 'px';   // CSS 스케일
canvas.style.height = window.innerHeight + 'px';
```

GPU 시간이 거의 1/4로 떨어진다면 대역폭/픽셀 바운드. 그대로면 ALU 바운드 또는 CPU 바운드.

**실험 2: Mipmap on/off**.

```
512x512 텍스처를 작게(64x64) 그리기
mipmap 없음:  L2 캐시 미스율 38%, GPU 4.2ms
mipmap 있음:  L2 캐시 미스율 6%,  GPU 1.1ms
```

**실험 3: Xcode "GPU bandwidth"** 메트릭 또는 RenderDoc의 "Memory access" 통계로 패스별 read/write 양 확인.

## ⚡ 성능 임팩트

| 케이스 | Before | After | 효과 |
|----|----|----|----|
| 4K 풀스크린 블러 원본 해상도 | 18 ms GPU | 1/4 해상도 ping-pong | 4.5 ms |
| RGBA8 4K 텍스처 100장 | VRAM 6.4GB, miss 폭증 | ASTC 4x4 | VRAM 1.6GB, GPU -35% |
| 모바일 그림자 맵 2048² | 12ms | 1024² + 캐시 | 4ms |
| WebGL FBO MSAA 4x | 23ms | TBDR storeOp: 'discard' | 8ms |
| Three.js 환경 맵 4K | 5.4ms | mipmap + 2K | 1.8ms |

**모바일 60fps 대역폭 가이드라인**:
- iPhone 15 Pro: ~150 GB/s 이론, 실효 60~80 GB/s를 GPU·CPU·디스플레이가 공유
- 프레임당 1.0~1.3GB 트래픽이 60fps 한계의 보수적 추정

## 🤔 트레이드오프

- **해상도 절반 vs 화질**: 1/4 해상도 블러는 거의 표시 안 나지만, UI 텍스트나 가는 선은 1/2만 줘도 흐려진다.
- **텍스처 압축 vs 품질**: ASTC 6x6은 4x4보다 2배 절감이지만 그래디언트에 밴딩이 생길 수 있다.
- **mipmap vs 메모리**: mipmap은 원본의 +33% 메모리 사용. 작은 UI 텍스처는 mipmap 없이 가는 게 낫다.
- **TBDR 친화 vs 패스 통합**: 패스를 합치면 store/load 비용은 줄지만 셰이더 복잡도와 분기가 증가.

## 📌 핵심 정리

- 셰이더는 종종 빠른데 **대역폭이 병목**이라 GPU 시간이 늘어난다.
- 해상도 2배 = 픽셀 4배 = 대역폭 4배. **dynamic resolution이 만능**.
- Mipmap은 화질 도구 이전에 **캐시·대역폭 도구**.
- 모바일 TBDR은 타일 메모리로 대역폭을 아끼지만, **store/load·MSAA resolve**를 잘못 쓰면 그 이점이 사라진다.
- 텍스처 압축(BC/ASTC/ETC2)으로 VRAM과 대역폭을 동시에 줄인다.

## 🤔 생각해볼 문제

1. RGBA8과 RGBA16F의 픽셀당 대역폭 차이는 2배다. HDR 색공간을 켜는 순간 풀스크린 효과 비용이 어떻게 변하는가?
2. iOS Metal의 `MTLStoreActionDontCare`가 TBDR에서 정확히 무엇을 절감하는가? Z 버퍼를 `dontcare`로 두는 게 안전한 시점은?
3. 4K 모니터에서 풀스크린 가우시안 블러(σ=20px)는 왜 일반적으로 1/4 해상도로 처리해도 시각적으로 동일한가?
4. 텍스처 캐시 미스가 증가하면 셰이더의 ALU 활용률도 떨어진다. 왜?

---

<div align="center">

[← 이전: Overdraw](./03-overdraw.md) | [🏠 홈](../README.md) | [다음: GPU 프로파일링 →](./05-gpu-profiling.md)

</div>
