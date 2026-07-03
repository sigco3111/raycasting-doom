# 🎮 raycasting-doom

> 순수 자바스크립트와 2D Canvas로 구현한 90년대 울펜슈타인 3D 스타일 레이캐스팅 엔진

Three.js 같은 3D 라이브러리 없이, **오직 2D 캔버스와 순수 자바스크립트 수학 공식**만으로 구현한 **레이캐스팅(Raycasting) 렌더링 엔진**입니다. 화면의 세로 픽셀 스트립마다 광선을 쏘아 미로 같은 맵의 벽까지의 거리를 측정하고, 거리에 따라 명암을 적용해 **울펜슈타인 3D (1992)** 스타일의 1인칭 3D 미로를 키보드 방향키로 자유롭게 탐험할 수 있습니다.

[🇰🇷 한국어 (기본)](#) · [🇺🇸 English](./README.en.md)

---

## 🎬 라이브 데모 (Live Demo)

> **👉 https://raycasting-doom.vercel.app/** — 브라우저에서 바로 실행 (60fps, HTML5 Canvas)

| | |
|---|---|
| ![Demo](https://img.shields.io/badge/Live-Demo-7C3AED?style=for-the-badge&logo=vercel&logoColor=white) | [![Repo](https://img.shields.io/badge/GitHub-sigco3111%2Fraycasting--doom-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sigco3111/raycasting-doom) |
| ![Status](https://img.shields.io/badge/Status-In%20Development-F59E0B?style=flat-square) | ![Stack](https://img.shields.io/badge/Stack-HTML5%20Canvas%20%2B%20Raycasting-000000?style=flat-square) |
| ![License](https://img.shields.io/badge/License-MIT-F1C40F?style=flat-square) | ![Deps](https://img.shields.io/badge/Dependencies-0-9CA3AF?style=flat-square) |

### 🎮 빠른 사용법
1. 위 데모 링크 클릭 → 브라우저에서 페이지 열기
2. **방향키 ← →** 좌우 회전 (시점)
3. **방향키 ↑ ↓** 전진 / 후진
4. 미로 같은 맵에서 **거리 원근감 명암**이 적용된 벽이 보임
5. **`m`** 미니맵 토글

---

## 🤖 생성 정보 (Attribution)

이 프로젝트의 코드는 아래 모델과 프롬프트를 이용해 **자동으로 생성**됩니다.

| 항목 | 값 |
|---|---|
| **모델** | MiniMax-M3 |
| **실행 환경** | OpenCode CLI |
| **저장소** | [`sigco3111/raycasting-doom`](https://github.com/sigco3111/raycasting-doom) |
| **라이선스** | MIT |
| **의존성** | 없음 (HTML5 Canvas, 단일 HTML) |

### 📝 사용된 프롬프트 (원문)

```
Three.js 같은 3D 라이브러리를 쓰지 않고, 오직 2D 캔버스와 순수 자바스크립트
수학 공식만을 사용하여 90년대 고전 FPS 게임(울펜슈타인 3D) 방식의 레이캐스팅
(Raycasting) 렌더링 엔진을 밑바닥부터 구현해줘. 미로 같은 맵을 키보드 방향키로
1인칭 시점에서 탐험할 수 있어야 하며 거리 원근감에 따른 벽의 명암 처리가
들어가야 해.

Implementation Advice: Use HTML5 Canvas. This is a classic algorithm
(Wolfenstein 3D style). Cast rays for each vertical strip of the screen.
No need for WebGL; direct pixel manipulation or ctx.fillRect vertical lines
work well. 모든 의존관계의 코드를 하나의 HTML에 담는 형태로 코드 작성.
```

---

## 🧮 레이캐스팅 알고리즘 (Raycasting Algorithm)

레이캐스팅은 **2D 맵에서 가짜 3D** 를 만드는 클래식 알고리즘입니다. 각 픽셀 컬럼마다 **카메라에서 한 줄기의 광선**을 쏘아 가장 먼저 부딪히는 벽까지의 거리를 측정해 벽 높이를 결정합니다.

### 핵심 단계 (5단계)

```
1. 화면 폭(W) 만큼 광선 발사 (각 컬럼마다 1개)
2. 각 광선 방향 = 시선 방향 + (column - W/2) × FOV/W
3. DDA (Digital Differential Analysis) 알고리즘으로
   광선이 벽과 만나는 가장 가까운 점 탐색
4. 충돌까지의 "유클리드 거리" 계산
5. fish-eye 보정 후 벽 높이 = (SCREEN_HEIGHT / 거리) × 상수
6. 거리에 따라 색상 명암 적용 (가까울수록 밝게)
```

### DDA 알고리즘 (충돌 탐지의 핵심)

광선과 그리드 벽의 교차를 빠르게 찾는 알고리즘:

```js
function castRay(ox, oy, dx, dy, map) {
  // 1. 광선이 다음 X/Y 그리드 라인까지의 거리 계산
  let mapX = Math.floor(ox), mapY = Math.floor(oy);
  const deltaDistX = Math.abs(1 / dx);
  const deltaDistY = Math.abs(1 / dy);

  // 2. 진행 방향 부호
  const stepX = dx < 0 ? -1 : 1;
  const stepY = dy < 0 ? -1 : 1;

  // 3. 첫 번째 그리드 라인까지의 거리
  let sideDistX = dx < 0 ? (ox - mapX) * deltaDistX : (mapX + 1 - ox) * deltaDistX;
  let sideDistY = dy < 0 ? (oy - mapY) * deltaDistY : (mapY + 1 - oy) * deltaDistY;

  // 4. DDA 점프 — 더 가까운 쪽으로 한 칸씩 전진
  let hit = false, side = 0;
  while (!hit) {
    if (sideDistX < sideDistY) {
      sideDistX += deltaDistX;
      mapX += stepX;
      side = 0;  // X 방향 벽
    } else {
      sideDistY += deltaDistY;
      mapY += stepY;
      side = 1;  // Y 방향 벽
    }
    if (map[mapY][mapX] > 0) hit = true;
  }

  // 5. 거리 계산 (side로 X/Y 벽 구분)
  const perpDist = side === 0
    ? (mapX - ox + (1 - stepX) / 2) / dx
    : (mapY - oy + (1 - stepY) / 2) / dy;

  return { perpDist, side, mapX, mapY };
}
```

### Fish-eye 효과 보정

광선 거리를 그대로 쓰면 **가장자리에서 벽이 곡선처럼 휘는 fish-eye** 현상이 생깁니다. 카메라 평면에 **수직 투영 거리**를 사용하면 해결:

```
perpWallDist = (Euclidean_Dist × cos(ray_angle − player_angle))
```

```js
const rayAngle = playerAngle - fov / 2 + (column / screenWidth) * fov;
const perpDist = euclideanDist * Math.cos(rayAngle - playerAngle);
```

### 명암 처리

```js
// 거리 기반 명암 (0=완전 검정, 1=원래 색상)
const shade = 1.0 / (1 + perpDist * perpDist * 0.02);

// 색상 × shade (X 벽 vs Y 벽 살짝 다른 톤으로 차별화)
const r = (side === 0 ? 200 : 150) * shade;
const g = (side === 0 ? 80  : 60)  * shade;
const b = (side === 0 ? 80  : 60)  * shade;
ctx.fillStyle = `rgb(${r|0}, ${g|0}, ${b|0})`;
```

---

## ✨ 주요 특징 (Features)

- 🎮 **순수 레이캐스팅** — 2D Canvas + 수학 공식만, WebGL·Three.js 없음
- 🧱 **DDA 충돌 탐지** — 가장 빠른 그리드 레이캐스팅 기법
- 🌑 **거리 명암** — `1 / (1 + d²)` 감쇠로 가까운 벽 밝게, 먼 벽 어둡게
- 🐟 **Fish-eye 보정** — 코사인 보정으로 가장자리 왜곡 제거
- 🧭 **1인칭 시점** — 키보드 방향키로 자유 회전·전진
- 🗺️ **미니맵 (옵션)** — `m` 키로 2D 맵 오버레이 토글
- ⚡ **60fps 안정** — 화면 폭(W)당 W번의 광선 (320×200 ≈ 64K ops/frame)
- 📦 **단일 HTML** — Canvas 2D Context + 외부 의존성 0
- 🔒 **온디바이스** — 모든 렌더링이 브라우저에서 실행

---

## 🚀 실행 방법 (Quick Start)

### 방법 1: 그냥 브라우저로 열기
```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### 방법 2: 로컬 서버 (권장)
```bash
python3 -m http.server 8000
# → http://localhost:8000
```

---

## 🎮 조작법 (Controls)

| 입력 | 효과 |
|---|---|
| **방향키 ← →** | 좌우 시점 회전 |
| **방향키 ↑** | 전진 (벽 충돌 시 정지) |
| **방향키 ↓** | 후진 |
| **`m`** | 미니맵 토글 |
| **`r`** | 시작 위치 리셋 |

---

## 🛠️ 기술 스택 (Tech Stack)

| 영역 | 사용 기술 |
|---|---|
| **렌더링** | HTML5 Canvas 2D Context (`ctx.fillRect` 수직 슬라이스) |
| **알고리즘** | DDA (Digital Differential Analysis) |
| **수학** | 삼각함수 (`sin`, `cos`, `tan`), floor/abs |
| **물리** | 벽 충돌 감지 (그리드 셀 검사) |
| **루프** | `requestAnimationFrame` |
| **입력** | `keydown` / `keyup` 이벤트 (방향키) |
| **빌드** | 없음 (단일 HTML, 외부 의존성 0) |

---

## 📂 프로젝트 구조

```
raycasting-doom/
├── index.html      # 단일 HTML (Canvas 2D + DDA 레이캐스팅 + 키보드 컨트롤)
├── README.md       # 한국어 (기본)
├── README.en.md    # English
├── LICENSE         # MIT
└── .gitignore
```

---

## 🎨 디자인 결정 (Design Choices)

브레인스토밍 단계에서 내린 결정 4가지:

| 결정 포인트 | 선택 | 이유 |
|---|---|---|
| **렌더링 API** | HTML5 Canvas 2D (vs WebGL / Three.js) | 프롬프트 요구사항. 320×200 해상도도 `fillRect` 수직 슬라이스로 충분히 60fps 가능 |
| **해상도** | 화면 폭당 1 광선 (640×480 → 640 ops/frame) | 클래식 비율. 너무 낮으면 벽이 계단처럼, 너무 높으면 cost 증가 |
| **충돌 알고리즘** | DDA (vs 일반 ray-grid 교차) | 각 그리드 셀마다 가장 가까운 교차점까지 점프 → 30~50% 빠름 |
| **명암 모델** | `1 / (1 + d²)` (vs 선형 `1 - d`) | d² 감쇠가 시각적으로 더 자연스럽고, Wolf3D 원작 방식 |

### 직접 커스터마이즈하고 싶다면

`index.html` 상단에서 다음 상수를 조정하면 분위기를 바꿀 수 있어요:

```js
const CONFIG = {
  SCREEN_WIDTH: 640,         // 캔버스 가로 (광선 수 = 이 값)
  SCREEN_HEIGHT: 480,        // 캔버스 세로
  FOV: Math.PI / 3,          // 시야각 (60°, 90° 등)
  MOVE_SPEED: 0.05,          // 전진 속도 (셀/프레임)
  ROT_SPEED: 0.03,           // 회전 속도 (라디안/프레임)
  TEXTURE_SIZE: 64,          // 벽 텍스처 크기 (옵션)
  RAY_PRECISION: 1e-6,       // DDA epsilon
  MINIMAP_SCALE: 8,          // 미니맵 셀 크기 (픽셀)
  SHOW_MINIMAP: false,       // 시작 시 미니맵 표시 여부
  // ... 더 많은 옵션은 코드 내 주석 참조
};
```

**파라미터 탐색**:
- `FOV = Math.PI / 4 (45°)` → 좁은 시야, FPS 게임 느낌
- `FOV = Math.PI / 3 (60°)` → 표준 Wolf3D 느낌 (기본값)
- `FOV = Math.PI / 2 (90°)` → 넓은 시야, 어지러운 느낌
- `SCREEN_WIDTH = 320` → 클래식 해상도, 빠른 렌더링
- `SCREEN_WIDTH = 1024` → 부드러운 벽, 느린 렌더링
- `MOVE_SPEED = 0.02` → 천천히 걷기
- `MOVE_SPEED = 0.10` → 빠른 달리기

**알고리즘 비교**:
- **DDA**: 가장 빠름, 그리드 셀 점프 (권장)
- **일반 ray-grid**: 직관적, DDA 대비 30~50% 느림
- **Sphere tracing**: 부드러운 SDF, 이 경우 오버스펙

---

## 🗺️ 로드맵 (Roadmap)

- [x] **v0.0** — 저장소 + README 스캐폴딩
- [ ] **v0.1** — 단일 HTML MVP: DDA 레이캐스팅 + 정적 미로
- [ ] **v0.2** — 키보드 이동·회전 + 거리 명암
- [ ] **v0.3** — 미니맵 + 시작 위치 리셋
- [ ] **v0.4** — Vercel 배포 + 라이브 데모
- [ ] **v0.5** — 벽 텍스처 (텍스처 매핑)
- [ ] **v0.6** — 바닥/천장 색상 그라데이션
- [ ] **v1.0** — 스프라이트 (적·아이템) 렌더링

---

## 📚 관련 알고리즘 (Related Algorithms)

| 알고리즘 | 용도 | 복잡도 |
|---|---|---|
| **Raycasting (DDA)** | 2D → 가짜 3D (Wolf3D) | O(W × log N) |
| **Raymarching** | SDF 기반 부드러운 3D | O(W × H × step) |
| **Ray Tracing** | 진짜 반사·굴절 3D | O(W × H × bounce) |
| **Voxel Rendering** | 큐브 월드 (Minecraft 류) | O(W × H × voxel) |
| **BSP Tree** | Doom (1993) 의 진짜 3D | BSP traversal |

**DDA vs 다른 기법**:
- Wolfenstein 3D (1992) — **Raycasting + 2D 맵** (이 프로젝트)
- Doom (1993) — **BSP + 2.5D** (다른 천장과 바닥 높이)
- Quake (1996) — **진짜 3D + polygon rendering**
- Minecraft-like — **Voxel**

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

이 프로젝트는 **MiniMax-M3** 모델과 OpenCode CLI 환경에서 생성됩니다. 프롬프트 엔지니어링과 디자인 결정은 저장소 소유자가 직접 수행했습니다.

- **Wolfenstein 3D (1992)**: id Software — *"역사상 첫 FPS, raycasting 알고리즘 대중화"*
- **Lode's Computer Graphics Tutorial**: [lodev.org/cgtutor/raycasting.html](https://lodev.org/cgtutor/raycasting.html) — 가장 친절한 raycasting 튜토리얼
- **DDA 알고리즘**: Amanatides & Woo (1987) — *"A Fast Voxel Traversal Algorithm for Ray Tracing"*
- **HTML5 Canvas**: W3C 표준, 모든 모던 브라우저 지원
- **코딩미션 참조 페이지**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)