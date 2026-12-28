# Filament Lab · Three.js 3D 布料模拟与丝袜物理实验室

**简体中文** · [English](README.en.md)

**[打开在线演示 · Live demo](https://guishiw.github.io/filament-lab/)** · 无需安装或 API Key · [本地运行](#本地运行)

[![Filament Lab 实机演示：拖动百褶裙裙摆，拉伸丝袜至破裂并放大查看破洞与抽丝 · Three.js cloth simulation](docs/demo.gif)](https://guishiw.github.io/filament-lab/)

在浏览器里拖动丝袜，观察织物从拉伸变薄到破裂抽丝的过程。捏住百褶裙下摆再松手，看褶皱如何随重力和微风摆动。拖动空白背景旋转视角，按 **R** 复原。

Filament Lab is an interactive **Three.js cloth simulation** running in WebGL. Stretch and tear stockings, or drag the hem of a pleated skirt to see position-based dynamics (PBD) in action. Custom GLSL shaders render the fabric as it moves.

| 想研究的效果 | 实现代码 |
| --- | --- |
| 丝袜拉伸、抽丝与裙摆碰撞 | [弹簧网格与 PBD 布料解算](src/physics.js) |
| 织物高光、透光与纹理 | [GLSL 着色器](src/shaders.js) · [程序化贴图](src/textiles.js) |
| 用文字或参考图生成搭配 | [AI 造型师与离线纹样生成](src/ai.js) |

## 核心能力

- **3D 织物物理与着色**：保形 Hermite 参数化人台、90Hz 丝袜弹性与动态抽丝/破口物理、百褶裙 PBD 布料与阵风模拟、GGX 皮肤微表面与各向异性丝袜着色。
- **人物与体型工作室（`人物与图片`）**：
  - 5 套内置人物预设：`经典比例`、`运动线条`、`丰润曲线`、`高挑修长`、`石膏人台`（哑光展示模式）。
  - 实时调节肤色基调（内置 8 色快捷肤色色卡 + 自由取色器）、肌肤光泽度、腿部围度、腰臀曲线与身高比例，物理抓取与碰撞自动按比例适配。
- **自定义图片与染色**：
  - 支持本地上传**丝袜印花/贴图**（支持混合强度与平铺密度调节）、**裙身面料图片**（支持平铺缩放）与**3D 舞台背景图**（支持模糊与压暗）。
  - 支持丝袜与裙身自定义染色吸色器，并可随时一键还原。
- **AI 造型师与程序化纹样（`AI 造型师`）**：
  - **自然语言搭配（Text-to-Look）**：输入中文/英文风格描述，自动生成并应用人物体型、肤色、丝袜/裙装材质、自定义染色、丹尼数、弹性、侧光、微风与舞台氛围。
  - **参考图识图复刻（Vision-to-3D）**：上传穿搭参考图，由多模态大模型解析色系、质感与造型并映射到 3D 舞台。
  - **AI 程序化织物纹样**：由大模型生成无缝 256×256 SVG 矢量织物图案，经严格安全清洗后实时光栅化为 512×512 无缝贴图，直接映射到丝袜或百褶裙。
  - **多服务商与零 Key 离线模式**：兼容 **OpenAI / DeepSeek / OpenRouter / Google Gemini / 本地 Ollama**（API Key 仅保存在浏览器 `localStorage`），未配置 Key 时也可直接使用内置离线智能搭配与离线 SVG 纹样引擎。

## 本地运行

```bash
npm install
npm run dev
```

启动后在浏览器（推荐 Chrome / Edge / Safari，需开启 WebGL 硬件加速）打开终端显示的本地地址（默认 `http://127.0.0.1:5173/`）。

生产构建：

```bash
npm run build
npm run preview
```

## 目录结构

- `index.html` — 页面骨架、SVG 图标与材质/人物图片/AI 造型师交互面板
- `src/styles.css` — 样式、响应式布局、背景舞台层与沉浸模式
- `src/textiles.js` — Canvas 2D 程序化皮肤场（血流/色素/毛囊、微皮纹法线）与面料贴图生成器（细网格、蕾丝提花、苏格兰斜纹格纹、磨毛呢料）
- `src/shaders.js` — 皮肤 GGX 微表面/石膏人台着色器、各向异性丝袜（含自定义染色与印花混合）着色器、百褶裙（含自定义面料贴图与染色）着色器、软阴影投影着色器
- `src/anatomy.js` — 人物体型预设、保形 Hermite 样条参数化人台建模、跨 UV 焊缝、多层服装网格、极坐标碰撞包络与 3D 针织手套
- `src/physics.js` — 90Hz 丝袜局部弹簧网格与碰撞解算（兼容体型缩放）、动态破口/抽丝梯纹生成、百褶裙 PBD 布料与阵风模拟、1024×1024 实时织物投影通道
- `src/audio.js` — 纯 Web Audio 合成的织物摩擦/回弹/撕裂音效、触觉反馈与环境氛围音
- `src/ai.js` — 多模型 AI 造型师（OpenAI 兼容接口 / Gemini REST / 本地 Ollama）、多模态识图、SVG 安全清洗与光栅化贴图、零 Key 离线引擎
- `src/main.js` — 正交相机、1×–8× 光标锚点缩放/平移/轨道控制、人物与自定义图片管理、AI 联动与应用主循环

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源。
