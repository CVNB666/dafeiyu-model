# 大肥鱼模型 · Da Fei Yu Model

> 一个 Q 版二头身手办风格的原创 3D 角色模型：蓝发少女 × 鲸鱼尾 × 女仆风蕾丝蓬蓬裙。

简体中文 | [English](README.en.md)

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/CVNB666/dafeiyu-model?label=Release&color=blue)](https://github.com/CVNB666/dafeiyu-model/releases/latest)
[![Format](https://img.shields.io/badge/Format-gltf%202.0%20(.glb)-9cf.svg)](#模型信息)

## 预览

- **在线 3D 预览（点击即看，可拖拽旋转 / 缩放 / 存图）**：<https://cvnb666.github.io/dafeiyu-model/>
- 动态效果视频：`效果图.mp4`（随 Release 附件提供）
- 实时 3D 查看：下载 `大肥鱼模型.glb` 后拖进 [glTF Viewer](https://gltf-viewer.donmccurdy.com/) 或 Blender，即可自由旋转查看

---

## 下载

**➡️ [前往 Releases 下载 `大肥鱼模型.glb`](https://github.com/CVNB666/dafeiyu-model/releases/latest)**

> 为什么不在仓库里直接放 GLB？原版文件为 118,257,856 字节（约 112.8 MiB），超过了 GitHub 单文件 100 MiB 的硬性限制，因此通过 Release 附件分发（单个附件上限 2 GiB）。

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| `大肥鱼模型.glb` | 原版模型（单文件，贴图已内嵌） | 118,257,856 字节（≈ 112.8 MiB） |

---

## 模型信息

| 项目 | 内容 |
| --- | --- |
| 名称 | 大肥鱼模型 |
| 格式 | glTF 2.0 二进制（`.glb`，单文件自包含） |
| 贴图 | 1 张 8192 × 8192 PNG（`baseColorTexture`，已内嵌） |
| 材质 | 1 个 PBR 材质（`metallicFactor = 0`，`roughnessFactor = 1`，单面 `OPAQUE`） |
| 网格 | 17 个部件（`part_0` ~ `part_16`），共 2,359,227 三角面 / 1,411,809 顶点 |
| 骨骼 / 动画 | 无（静态手办模型，无 `skin`、无 `animation`、无 `camera`） |
| 法线 | 文件未内嵌 `NORMAL` 属性，导入后由软件平滑计算即可 |
| 包围盒 | 约 0.55 × 1.00 × 0.74（X × Y × Z，单位按米，Y 轴向上，高 1.0） |
| 正面朝向 | +X 方向（导入 three.js / Blender 后绕 Y 轴旋转 −90° 即正对镜头） |
| 导出工具 | `pygltflib@v1.16.5` |

### 结构特点

- 17 个网格部件已合并为一个接近水密的整体：全网格仅 1 条开放边、2 条非流形边。
- 造型细节：长卷发、蕾丝蓬蓬裙、泡泡袜小皮鞋、鲸鱼（鱼）尾，头顶为花环状发饰 + 小挂环（挂件 / 钥匙扣形态）。
- 贴图为手绘风彩绘；若使用自写渲染器，注意 UV 的 V 方向需按 `v' = 1 − v` 采样才是正向贴图（glTF 标准加载器会自动处理，无需关心）。

> 提示：236 万面适合离线渲染 / 3D 打印；若用于网页实时预览，建议先用 Blender 或 MeshLab 做减面（一般 10 万 ~ 40 万面即可）。

---

## 使用方式

### Blender

1. `文件 → 导入 → glTF 2.0 (.glb/.gltf)`，选中 `大肥鱼模型.glb`。
2. 导入后选中全部网格执行 `Object → Shade Smooth`，即可得到平滑外观。
3. 可直接用于渲染、三渲二或 3D 打印（导出 STL 前建议先检查 / 修复壳体）。

### three.js

```js
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";

const loader = new GLTFLoader();
loader.load("大肥鱼模型.glb", (gltf) => {
  gltf.scene.rotation.y = -Math.PI / 2; // 让正面朝向相机
  scene.add(gltf.scene);
});
```

### 3D 打印

- 模型基本水密，仍建议在切片软件中做一次“修复 / 补洞”。
- 默认高度约 1.0 单位，可按需等比缩放（例如缩放到 100 mm 作为手办高度）。

---

## 许可协议

本项目采用 **[CC BY-NC 4.0（知识共享 署名-非商业性使用 4.0 国际）](LICENSE)** 开源。

你可以自由地：

- **共享** — 以任何媒介或格式复制、发布、发行本作品
- **演绎** — 修改、转换、二次创作

但必须遵守：

- **署名** — 注明原作者（CVNB666）并附上来源链接，同时说明是否做出修改
- **非商业** — 不得将本作品用于商业目的

署名示例：

```text
「大肥鱼模型」by CVNB666, licensed under CC BY-NC 4.0
https://github.com/CVNB666/dafeiyu-model
```

> 如需**商业授权**，请联系作者另行协商。

---

## 仓库结构

```text
dafeiyu-model/
├── README.md          # 中文说明（默认）
├── README.en.md       # English documentation
├── LICENSE            # CC BY-NC 4.0 协议全文
├── .gitattributes     # Git LFS 规则（*.glb 等二进制大文件）
├── index.html         # 单文件在线 3D 预览（GitHub Pages 入口）
└── .gitignore
```

> 说明：`.gitattributes` 已配置 `*.glb` 等大文件走 Git LFS。若你计划把模型直接提交进仓库，请先安装 `git-lfs` 并执行 `git lfs install`；原版 GLB 目前通过 Release 附件分发。

---

## 致谢 & 反馈

- 作者：[@CVNB666](https://github.com/CVNB666)
- 问题反馈与建议：欢迎提 [Issue](https://github.com/CVNB666/dafeiyu-model/issues)
