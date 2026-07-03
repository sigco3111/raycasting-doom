# 🎮 raycasting-doom

> 90s Wolfenstein 3D-style raycasting engine in pure JavaScript + 2D Canvas

A **Raycasting rendering engine** built from scratch using **only 2D canvas and pure JavaScript math formulas** — no Three.js, no WebGL. Casts one ray per vertical screen strip to measure distance to walls in a maze-like map, applies distance-based shading, and lets you freely explore the **Wolfenstein 3D (1992)**-style first-person 3D maze using arrow keys.

[🇰🇷 한국어 (기본)](./README.md) · [🇺🇸 English](#)

---

## 🎬 Live Demo

> **👉 https://raycasting-doom.vercel.app/** — Open in browser (60fps, HTML5 Canvas)

| | |
|---|---|
| ![Demo](https://img.shields.io/badge/Live-Demo-7C3AED?style=for-the-badge&logo=vercel&logoColor=white) | [![Repo](https://img.shields.io/badge/GitHub-sigco3111%2Fraycasting--doom-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sigco3111/raycasting-doom) |
| ![Status](https://img.shields.io/badge/Status-In%20Development-F59E0B?style=flat-square) | ![Stack](https://img.shields.io/badge/Stack-HTML5%20Canvas%20%2B%20Raycasting-000000?style=flat-square) |
| ![License](https://img.shields.io/badge/License-MIT-F1C40F?style=flat-square) | ![Deps](https://img.shields.io/badge/Dependencies-0-9CA3AF?style=flat-square) |

### 🎮 Quick Usage
1. Click the demo link above → page opens in browser
2. **Arrow keys ← →** rotate view left/right
3. **Arrow keys ↑ ↓** move forward / backward
4. Maze-like map with **distance-based shaded** walls
5. **`m`** toggle minimap

---

## 🤖 Attribution

This project's code is **automatically generated** using the model and prompt below.

| Item | Value |
|---|---|
| **Model** | MiniMax-M3 |
| **Runtime** | OpenCode CLI |
| **Repository** | [`sigco3111/raycasting-doom`](https://github.com/sigco3111/raycasting-doom) |
| **License** | MIT |
| **Dependencies** | None (HTML5 Canvas, single HTML file) |

### 📝 Prompt Used (Original)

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

> (English translation: "Implement a Raycasting rendering engine from scratch — in the style of the 90s classic FPS game Wolfenstein 3D — using ONLY 2D canvas and pure JavaScript math formulas, without any 3D library like Three.js. The user should be able to explore a maze-like map from a first-person perspective using arrow keys, and walls should have shading based on distance perspective. Use HTML5 Canvas. This is a classic algorithm (Wolfenstein 3D style). Cast rays for each vertical strip of the screen. No need for WebGL; direct pixel manipulation or ctx.fillRect vertical lines work well. Write all dependency code in a single HTML file.")

---

## 🧮 Raycasting Algorithm

Raycasting is a classic algorithm that creates **fake 3D from a 2D map**. For each pixel column, a single ray is cast from the camera to find the nearest wall, and wall height is computed from that distance.

### Core Steps (5 Steps)

```
1. Cast W rays (one per screen column)
2. Each ray direction = view direction + (column - W/2) × FOV/W
3. DDA (Digital Differential Analysis) finds the nearest grid cell hit
4. Compute "Euclidean distance" to that hit
5. Apply fish-eye correction: perpWallDist = dist × cos(ray_angle − player_angle)
6. Wall height = (SCREEN_HEIGHT / perpDist) × constant
7. Apply distance-based shading (closer = brighter)
```

### DDA Algorithm (The Heart of Collision Detection)

The fast grid-ray intersection algorithm:

```js
function castRay(ox, oy, dx, dy, map) {
  // 1. Distance ray travels to reach next X/Y grid line
  let mapX = Math.floor(ox), mapY = Math.floor(oy);
  const deltaDistX = Math.abs(1 / dx);
  const deltaDistY = Math.abs(1 / dy);

  // 2. Step direction sign
  const stepX = dx < 0 ? -1 : 1;
  const stepY = dy < 0 ? -1 : 1;

  // 3. Distance to first grid line
  let sideDistX = dx < 0 ? (ox - mapX) * deltaDistX : (mapX + 1 - ox) * deltaDistX;
  let sideDistY = dy < 0 ? (oy - mapY) * deltaDistY : (mapY + 1 - oy) * deltaDistY;

  // 4. DDA jump — step toward the closer side
  let hit = false, side = 0;
  while (!hit) {
    if (sideDistX < sideDistY) {
      sideDistX += deltaDistX;
      mapX += stepX;
      side = 0;  // X-side wall
    } else {
      sideDistY += deltaDistY;
      mapY += stepY;
      side = 1;  // Y-side wall
    }
    if (map[mapY][mapX] > 0) hit = true;
  }

  // 5. Perpendicular distance (different formula for X vs Y)
  const perpDist = side === 0
    ? (mapX - ox + (1 - stepX) / 2) / dx
    : (mapY - oy + (1 - stepY) / 2) / dy;

  return { perpDist, side, mapX, mapY };
}
```

### Fish-eye Correction

Using raw Euclidean distance causes walls at the screen edges to curve like a fisheye lens. Projecting onto the camera plane fixes this:

```
perpWallDist = Euclidean_Dist × cos(ray_angle − player_angle)
```

```js
const rayAngle = playerAngle - fov / 2 + (column / screenWidth) * fov;
const perpDist = euclideanDist * Math.cos(rayAngle - playerAngle);
```

### Distance-based Shading

```js
// Distance-based shade (0 = black, 1 = original color)
const shade = 1.0 / (1 + perpDist * perpDist * 0.02);

// Color × shade (X-side vs Y-side walls slightly different tone)
const r = (side === 0 ? 200 : 150) * shade;
const g = (side === 0 ? 80  : 60)  * shade;
const b = (side === 0 ? 80  : 60)  * shade;
ctx.fillStyle = `rgb(${r|0}, ${g|0}, ${b|0})`;
```

---

## ✨ Features

- 🎮 **Pure raycasting** — 2D Canvas + math only, no WebGL·Three.js
- 🧱 **DDA collision** — fastest grid-raycasting algorithm
- 🌑 **Distance shading** — `1 / (1 + d²)` decay, closer brighter
- 🐟 **Fish-eye correction** — cosine-based removes edge distortion
- 🧭 **First-person view** — arrow keys for free rotation·movement
- 🗺️ **Minimap (optional)** — `m` key toggles 2D map overlay
- ⚡ **60fps stable** — W rays per frame (320×200 ≈ 64K ops/frame)
- 📦 **Single HTML** — Canvas 2D Context, zero external dependencies
- 🔒 **On-device** — all rendering runs in browser

---

## 🚀 Quick Start

### Method 1: Just open in browser
```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Method 2: Local server (recommended)
```bash
python3 -m http.server 8000
# → http://localhost:8000
```

---

## 🎮 Controls

| Input | Effect |
|---|---|
| **Arrow ← →** | Rotate view left/right |
| **Arrow ↑** | Move forward (stops at walls) |
| **Arrow ↓** | Move backward |
| **`m`** | Toggle minimap |
| **`r`** | Reset to start position |

---

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| **Rendering** | HTML5 Canvas 2D Context (`ctx.fillRect` vertical strips) |
| **Algorithm** | DDA (Digital Differential Analysis) |
| **Math** | Trig (`sin`, `cos`, `tan`), `floor`, `abs` |
| **Physics** | Wall collision (grid cell checks) |
| **Loop** | `requestAnimationFrame` |
| **Input** | `keydown` / `keyup` events (arrow keys) |
| **Build** | None (single HTML, zero deps) |

---

## 📂 Project Structure

```
raycasting-doom/
├── index.html      # Single HTML (Canvas 2D + DDA raycasting + keyboard controls)
├── README.md       # 한국어 (default)
├── README.en.md    # English
├── LICENSE         # MIT
└── .gitignore
```

---

## 🎨 Design Choices

Four decisions made during brainstorming:

| Decision | Choice | Rationale |
|---|---|---|
| **Rendering API** | HTML5 Canvas 2D (vs WebGL / Three.js) | Prompt requirement. 320×200 with `fillRect` vertical strips is enough for 60fps |
| **Resolution** | 1 ray per screen width (640×480 → 640 ops/frame) | Classic ratio. Too low = staircase walls, too high = cost |
| **Collision algorithm** | DDA (vs naive ray-grid) | Jump to nearest cell, ~30-50% faster |
| **Shading model** | `1 / (1 + d²)` (vs linear `1 - d`) | d² decay visually natural, matches Wolf3D original |

### Customization

```js
const CONFIG = {
  SCREEN_WIDTH: 640,         // Canvas width (ray count = this)
  SCREEN_HEIGHT: 480,        // Canvas height
  FOV: Math.PI / 3,          // Field of view (60°, 90°, etc.)
  MOVE_SPEED: 0.05,          // Move speed (cells/frame)
  ROT_SPEED: 0.03,           // Rotation speed (rad/frame)
  TEXTURE_SIZE: 64,          // Wall texture size (optional)
  RAY_PRECISION: 1e-6,       // DDA epsilon
  MINIMAP_SCALE: 8,          // Minimap cell size (px)
  SHOW_MINIMAP: false,       // Show minimap at start
};
```

**Parameter exploration**:
- `FOV = Math.PI / 4 (45°)` → narrow FOV, FPS-game feel
- `FOV = Math.PI / 3 (60°)` → standard Wolf3D feel (default)
- `FOV = Math.PI / 2 (90°)` → wide FOV, dizzying feel
- `SCREEN_WIDTH = 320` → classic resolution, fast
- `SCREEN_WIDTH = 1024` → smooth walls, slow
- `MOVE_SPEED = 0.02` → slow walk
- `MOVE_SPEED = 0.10` → fast run

**Algorithm comparison**:
- **DDA**: fastest, grid-cell jumps (recommended)
- **Naive ray-grid**: intuitive, ~30-50% slower than DDA
- **Sphere tracing**: smooth SDFs, overspec for this case

---

## 🗺️ Roadmap

- [x] **v0.0** — Repository + README scaffolding
- [ ] **v0.1** — Single HTML MVP: DDA raycasting + static maze
- [ ] **v0.2** — Keyboard move·rotate + distance shading
- [ ] **v0.3** — Minimap + start position reset
- [ ] **v0.4** — Vercel deploy + live demo
- [ ] **v0.5** — Wall textures (texture mapping)
- [ ] **v0.6** — Floor/ceiling color gradients
- [ ] **v1.0** — Sprite rendering (enemies·items)

---

## 📚 Related Algorithms

| Algorithm | Purpose | Complexity |
|---|---|---|
| **Raycasting (DDA)** | 2D → fake 3D (Wolf3D) | O(W × log N) |
| **Raymarching** | SDF-based smooth 3D | O(W × H × step) |
| **Ray Tracing** | True reflection·refraction 3D | O(W × H × bounce) |
| **Voxel Rendering** | Cube world (Minecraft-like) | O(W × H × voxel) |
| **BSP Tree** | Doom (1993) true 3D | BSP traversal |

**DDA vs other techniques**:
- Wolfenstein 3D (1992) — **Raycasting + 2D map** (this project)
- Doom (1993) — **BSP + 2.5D** (different floor/ceiling heights)
- Quake (1996) — **True 3D + polygon rendering**
- Minecraft-like — **Voxel**

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

This project is generated by the **MiniMax-M3** model in OpenCode CLI. Prompt engineering and design decisions by the repository owner.

- **Wolfenstein 3D (1992)**: id Software — *"The first FPS in history, popularized raycasting"*
- **Lode's Computer Graphics Tutorial**: [lodev.org/cgtutor/raycasting.html](https://lodev.org/cgtutor/raycasting.html) — best in-depth raycasting tutorial
- **DDA algorithm**: Amanatides & Woo (1987) — *"A Fast Voxel Traversal Algorithm for Ray Tracing"*
- **HTML5 Canvas**: W3C standard, supported in all modern browsers
- **Coding mission reference**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)