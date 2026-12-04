# Rainy Night Park · 雨夜公园

A **cel-shaded (三渲二) miniature park diorama** built with **Three.js 0.170.0**.
Single HTML file. **Zero external assets** — every texture (moon surface, wet-stone sheen, LEGO face) is drawn at runtime with Canvas 2D, and every mesh is generated procedurally in code.

一个用 Three.js 做的**三渲二微缩公园场景**：一个 20×20 的黑色哑光展台上，有起伏草地、横穿石板路、东北角的歇脚地、北侧整面无窗的楼，夜里下雨、白天放晴。
**整个项目只有一个 `index.html`，没有一张外部贴图、没有一个外部模型。**

---

## Preview

| Rainy night | Sunny day |
| --- | --- |
| ![night](shots/phase5-01-default.png) | ![day](shots/phase5-06-day.png) |

| 1280×720 | Portrait 400×860 |
| --- | --- |
| ![720p](shots/phase6-01-1280x720.png) | ![portrait](shots/phase6-02-portrait.png) |

---

## How to run

ES modules need a real HTTP server — **don't open the file with `file://`**.

```bash
npx serve .          # then open the printed URL
# or
python -m http.server 8123   # then open http://127.0.0.1:8123
```

Left-top toggle switches between **Rainy night** and **Sunny day**.
Left-drag to orbit, right-drag to pan, wheel to zoom.

---

## What's inside

**Terrain & paving**
- 3-octave value-noise fBm height field shared by grass, slabs and pebbles
- Stone path with four-corner plane fitting (each slab sits flush on the slope)
- Pebble bands scattered by noise density, instanced (≈1,800 instances)
- Curved spur path climbing onto the raised terrace
- Terrace with running-bond plank tiles, dry-stone brick walls and a doorway

**Cel shading & outlines**
- Every material converted to `MeshToonMaterial` with a 3-step gradient map
- Screen-space constant-width outlines (back-face hull, clip-space normal extrusion) for all objects, including instanced meshes

**Night rain**
- 2,000 slanted rain streaks recycled in a loop
- A real moon sphere (Canvas-drawn maria + craters) that also drives the moonlight direction
- Two street lamps: warm spot lights with soft shadows, ground halos, wet-stone sheen decals
- Japanese stone lantern, vending machine, bench, flower bed

**Day**
- Sun from the south-east, gradient sky, drifting sakura petals
- An elderly couple walking hand in hand along the main path

**LEGO minifigs**
- Built from primitives with a Canvas-drawn cartoon face mapped onto the head cylinder
- C-shaped claw hands, an umbrella held by the left hand, the right arm around the waist

**UI**
- Weather toggle (rainy night / sunny day) with two full presets
- Camera auto-fits the viewport (landscape keeps the default shot, portrait backs the camera off)

---

## Tech notes

- Three.js **0.170.0** via import map, no build step, no npm dependencies
- Procedural geometry: rough-box builder for bricks/tiles with per-face flat normals
- Instancing everywhere it matters (pebbles, bricks, floor tiles, tufts, flowers)
- No textures, no models, no fonts — only Canvas-generated maps

---

## Repo layout

```
index.html    the whole scene (single file)
shots/        screenshots from each build phase
SPEC.md       the design spec this scene was built against
```

---

## License

Personal project — free to read and learn from.
