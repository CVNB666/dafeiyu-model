# Da Fei Yu Model (大肥鱼模型)

> An original chibi (two-head-tall) figurine-style 3D character: a blue-haired girl with a whale tail and a frilly maid-style dress.

[简体中文](README.md) | English

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/CVNB666/dafeiyu-model?label=Release&color=blue)](https://github.com/CVNB666/dafeiyu-model/releases/latest)
[![Format](https://img.shields.io/badge/Format-gltf%202.0%20(.glb)-9cf.svg)](#model-information)

## Preview

- **Live 3D preview (drag to orbit, zoom, save PNG):** <https://cvnb666.github.io/dafeiyu-model/>
- Motion showcase: `效果图.mp4` (attached to the GitHub Release)
- Live 3D: download `大肥鱼模型.glb` and drag it into [glTF Viewer](https://gltf-viewer.donmccurdy.com/) or Blender to orbit around it freely

---

## Download

**➡️ [Get `大肥鱼模型.glb` from Releases](https://github.com/CVNB666/dafeiyu-model/releases/latest)**

> Why isn't the GLB stored directly in the repository? The original file is 118,257,856 bytes (≈ 112.8 MiB), which exceeds GitHub's hard limit of 100 MiB per file. It is therefore distributed as a Release asset (up to 2 GiB per asset).

| File | Description | Size |
| --- | --- | --- |
| `大肥鱼模型.glb` | Original model (single self-contained file, texture embedded) | 118,257,856 bytes (≈ 112.8 MiB) |

---

## Model Information

| Item | Details |
| --- | --- |
| Name | 大肥鱼模型 (Da Fei Yu Model) |
| Format | glTF 2.0 binary (`.glb`, self-contained) |
| Texture | 1 × 8192 × 8192 PNG (`baseColorTexture`, embedded) |
| Material | 1 PBR material (`metallicFactor = 0`, `roughnessFactor = 1`, single-sided, `OPAQUE`) |
| Geometry | 17 parts (`part_0` – `part_16`), 2,359,227 triangles / 1,411,809 vertices in total |
| Rig / Animation | None (static figurine; no `skin`, no `animation`, no `camera`) |
| Normals | No `NORMAL` attribute embedded — let your DCC tool compute smooth normals on import |
| Bounding box | ≈ 0.55 × 1.00 × 0.74 (X × Y × Z, meters by convention, Y-up, 1.0 tall) |
| Front direction | +X (rotate −90° around Y in three.js / Blender to face the camera) |
| Exported with | `pygltflib@v1.16.5` |

### Notes on the mesh

- The 17 mesh parts form a nearly watertight whole: only 1 boundary edge and 2 non-manifold edges across the entire mesh.
- Details: long wavy hair, frilly layered dress, ankle socks and loafers, a whale (fish) tail, and a halo-like braided headdress with a small hanging loop on top (keychain / charm style).
- The texture is hand-painted; if you use a custom renderer, note that the UV V axis needs `v' = 1 − v` to sample the artwork upright (standard glTF loaders handle this automatically).

> Tip: 2.36M triangles is great for offline rendering / 3D printing. For real-time web preview, decimate first with Blender or MeshLab (≈ 100k–400k triangles is usually enough).

---

## Usage

### Blender

1. `File → Import → glTF 2.0 (.glb/.gltf)` and pick `大肥鱼模型.glb`.
2. Select all meshes and run `Object → Shade Smooth` for a smooth look.
3. Ready for rendering, toon shading, or 3D printing (check / repair the shell before exporting STL).

### three.js

```js
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";

const loader = new GLTFLoader();
loader.load("大肥鱼模型.glb", (gltf) => {
  gltf.scene.rotation.y = -Math.PI / 2; // face the camera
  scene.add(gltf.scene);
});
```

### 3D printing

- The mesh is almost watertight; still, run a “repair / fill holes” pass in your slicer.
- Default height is about 1.0 unit — scale uniformly as needed (e.g. to 100 mm for a figurine).

---

## License

This project is released under **[CC BY-NC 4.0 (Attribution-NonCommercial 4.0 International)](LICENSE)**.

You are free to:

- **Share** — copy and redistribute the material in any medium or format
- **Adapt** — remix, transform, and build upon the material

Under the following terms:

- **Attribution** — credit the author (CVNB666), link back to the source, and indicate if changes were made
- **NonCommercial** — you may not use the material for commercial purposes

Attribution example:

```text
"大肥鱼模型" (Da Fei Yu Model) by CVNB666, licensed under CC BY-NC 4.0
https://github.com/CVNB666/dafeiyu-model
```

> For **commercial licensing**, please contact the author to arrange a separate agreement.

---

## Repository Layout

```text
dafeiyu-model/
├── README.md          # Chinese documentation (default)
├── README.en.md       # English documentation (this file)
├── LICENSE            # Full text of CC BY-NC 4.0
├── .gitattributes     # Git LFS rules (*.glb and other large binaries)
├── index.html         # Single-file live 3D preview (GitHub Pages entry)
└── .gitignore
```

> Note: `.gitattributes` routes `*.glb` and other large files through Git LFS. If you plan to commit the model directly, install `git-lfs` and run `git lfs install` first; the original GLB is currently distributed as a Release asset.

---

## Credits & Feedback

- Author: [@CVNB666](https://github.com/CVNB666)
- Issues and suggestions: feel free to open an [Issue](https://github.com/CVNB666/dafeiyu-model/issues)
