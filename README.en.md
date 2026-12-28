<h1 align="center">Filament Lab — Interactive 3D Stocking Simulator</h1>

<p align="center">
  Stretch, tear and customize virtual stockings with real-time fabric physics. Play directly in your browser.<br>
  <sub><a href="README.md">简体中文</a> · <strong>English</strong></sub>
</p>

<p align="center">
  <a href="https://guishiw.github.io/filament-lab/"><strong>▶ Live demo</strong></a> &nbsp;·&nbsp; <a href="#controls">Controls</a> &nbsp;·&nbsp; <a href="#features">Features</a> &nbsp;·&nbsp; <a href="#run-locally">Run locally</a> &nbsp;·&nbsp; <a href="#source-guide">Source guide</a>
</p>

<p align="center">
  <a href="https://guishiw.github.io/filament-lab/"><img src="docs/demo.gif" width="768" alt="Drag and release a pleated skirt, then stretch a stocking until it tears and see the run up close"></a><br>
  <sub>No installation or API key required</sub>
</p>

## Controls

Pull the hem of the pleated skirt to one side and let go. Watch the folds settle under gravity and sway in the breeze. Then stretch a stocking to see the fabric thin, tear and develop a run.

The demo interface is in Chinese. If the controls guide appears, select **开始体验** (Start).

| Action | Controls |
| --- | --- |
| Stretch the fabric | Drag a stocking or the edge of a tear, or hold <kbd>Space</kbd> and press an arrow key. |
| Move the skirt | Drag the lower edge of the skirt sideways or up, then release. |
| Rotate the view | Drag the background, right-drag, or use the arrow keys. |
| Zoom from 1× to 8× | Scroll or pinch with two fingers. |
| Pan | Drag with the middle mouse button or hold <kbd>Alt</kbd> while dragging. |
| Undo a tear | Press <kbd>Ctrl+Z</kbd> or <kbd>⌘Z</kbd>. |
| Reset the scene | Press <kbd>R</kbd>. |

## Features

### Fabric physics and rendering

Filament Lab runs in your browser using Three.js and WebGL. It combines a spring mesh for the stockings with position-based dynamics (PBD) for the skirt. Custom GLSL shaders control how light catches the fibers as the fabric moves.

- A 90 Hz spring simulation models local stretching and tearing. Pull near the hem to see the stocking push the skirt up.
- The skirt responds to gravity, collisions and gusts of wind. The collision geometry adapts to the mannequin’s proportions.
- Canvas 2D generates fabric textures. GLSL shaders render directional highlights on stockings and use a GGX model for skin reflections.
- Web Audio synthesizes the sounds of fabric rubbing, snapping back and tearing.

### Mannequins and custom textures

Open **人物与图片** (Character & Images) to customize the scene.

- Choose from five presets, including a matte plaster mannequin. Adjust height, leg circumference, waist and hip proportions, skin tone and gloss.
- Upload a print for the stockings or a fabric sample for the skirt. Adjust the pattern scale, blend the stocking print with the base material, or use the color picker to dye either garment.
- Add a background image and adjust its blur and brightness.

### AI stylist

Open **AI 造型师** (AI Stylist) to build an outfit from a description or reference image.

- **Text to outfit.** Describe a look in English or Chinese to adjust colors, fabrics, stocking denier, elasticity, lighting and wind.

  > “A navy pleated skirt with a fine plaid pattern, sheer gray stockings and soft side lighting.”

- **Reference images.** With a vision-capable model, upload a photo to match its palette and materials to the 3D scene.
- **Seamless patterns.** Generate a repeating SVG pattern and apply it as a texture to either garment.

The built-in offline mode supports outfit suggestions and pattern generation without an API key. You can also configure OpenAI, DeepSeek, OpenRouter, Google Gemini or a local Ollama server. Model capabilities vary. The app saves configured API keys in the browser’s `localStorage`.

## Run locally

Install Node.js and npm, then run the following commands in a terminal.

```bash
git clone https://github.com/guishiw/filament-lab.git
cd filament-lab
npm ci
npm run dev
```

Open the local URL printed by Vite in a browser with WebGL and hardware acceleration enabled.

**Build and preview locally**

```bash
npm run build
npm run preview
```

## Source guide

| File | What to look for |
| --- | --- |
| [index.html](index.html) | Scene layout, SVG icons and control panels |
| [src/styles.css](src/styles.css) | Responsive layout, stage backgrounds and immersive mode |
| [src/physics.js](src/physics.js) | Spring mesh, tears, skirt constraints, collisions and wind |
| [src/shaders.js](src/shaders.js) | Skin, fabric, custom prints and soft shadows |
| [src/textiles.js](src/textiles.js) | Procedural skin, lace, plaid and woven textures |
| [src/anatomy.js](src/anatomy.js) | Parametric mannequin, garment meshes and collision geometry |
| [src/audio.js](src/audio.js) | Synthesized fabric sounds, ambience and haptic feedback |
| [src/ai.js](src/ai.js) | Model providers, offline styling and SVG processing |
| [src/main.js](src/main.js) | Camera controls, input handling and animation loop |

## License

Released under the [MIT License](LICENSE).
