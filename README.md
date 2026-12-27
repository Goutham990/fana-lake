# Fana Lake

An interactive, real-time lake environment rendered in the browser with **Three.js, WebGL2, and custom GLSL shaders**. Fana Lake is designed as a quiet digital nature scene: a living water surface surrounded by floating vegetation, flowers, fish, and small wildlife, with an optional procedural ambient soundscape.

<p align="center">
  <a href="https://goutham990.github.io/fana-lake/">Live Experience</a>
  ·
  <a href="https://github.com/Goutham990/fana-lake">Source Code</a>
</p>

---

## Overview

Fana Lake turns a single browser canvas into a continuously animated lake. The scene combines GPU-rendered water, layered environmental details, and independently animated natural elements to create a calm, immersive experience.

Move your cursor across the water to disturb the surface and create ripples. Enable sound to add a softly generated atmosphere of water and bird-like calls.

## Features

- **Real-time water simulation** — a shader-driven water surface with evolving waves, reflections, highlights, and interactive ripples.
- **Interactive water** — cursor movement and click/tap interactions disturb the surface.
- **Living lake environment** — animated koi fish, water striders, dragonflies, and a passing kite.
- **Floating vegetation** — procedurally rendered lily pads, detailed veins, and sculpted water-lily flowers.
- **Atmospheric environment** — layered sky and tree reflections, sunlight, breeze effects, and gently moving foliage.
- **Procedural soundscape** — optional ambient water and bird-like sounds generated in the browser using the Web Audio API.
- **Responsive full-screen canvas** — adapts the scene to the browser viewport, including mobile viewport sizing.
- **Reduced-motion awareness** — responds to the operating system's `prefers-reduced-motion` setting.
- **Graceful WebGL2 fallback** — displays a clear message when the browser does not support the required graphics context.

## Preview

Experience the live project:

**[goutham990.github.io/fana-lake](https://goutham990.github.io/fana-lake/)**

## Interaction

| Interaction | Result |
|---|---|
| Move the cursor over the lake | Creates gentle water disturbances and ripples |
| Click or tap the water | Produces a localized ripple and, when sound is enabled, a splash effect |
| Select the sound icon | Turns the procedural ambient soundscape on or off |

The soundscape starts muted. Audio is initialized only after the user interacts with the sound control, in keeping with browser audio-playback restrictions.

## Technology

| Technology | Role |
|---|---|
| HTML5 | Page structure and full-screen canvas |
| CSS3 | Layout, responsive viewport behavior, and interface styling |
| JavaScript (Vanilla) | Scene setup, animation, interaction, and procedural content |
| [Three.js](https://threejs.org/) r128 | WebGL rendering and 3D scene management |
| [WebGL2](https://developer.mozilla.org/en-US/docs/Web/API/WebGL2RenderingContext) | GPU rendering context |
| GLSL | Custom shaders for water, lighting, reflections, and natural materials |
| [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) | Procedural ambient audio |
| [Google Fonts — Inter](https://fonts.google.com/specimen/Inter) | Interface typography |

Three.js and the Inter font are loaded from external CDNs. There is no application framework, package manager, backend, or build step.

## Getting Started

### Requirements

- A modern browser with **WebGL2** support.
- An internet connection to load the external Three.js library and Google Font.
- Audio support in the browser for the optional soundscape.

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Goutham990/fana-lake.git
   ```

2. Open the project folder:

   ```bash
   cd fana-lake
   ```

3. Start a local static server.

   With Python:

   ```bash
   python -m http.server 8000
   ```

4. Visit:

   ```text
   http://localhost:8000
   ```

You can also open `index.html` directly in a modern browser. A local server is recommended for consistent browser behavior.

## Project Structure

```text
fana-lake/
├── index.html    # Complete application: markup, styles, shaders, and JavaScript
└── README.md     # Project documentation
```

The application is intentionally self-contained: rendering logic, shader source, procedural textures, scene elements, and audio generation live in `index.html`.

## How It Works

### Rendering

Three.js creates the WebGL2 renderer and manages the scene, camera, geometry, materials, and render targets. Custom GLSL shader materials handle much of the visual appearance, including water behavior, lighting, reflections, and the surface details of the vegetation.

### Procedural environment

Textures and visual details are generated in the browser rather than loaded as a collection of image assets. The environment combines water, sky and tree reflections, floating plant life, flowers, and animated wildlife.

### Water interaction

Pointer input is translated into lake-space coordinates. The simulation uses those coordinates to introduce disturbances into the water, allowing ripples to spread through the rendered surface.

### Sound

The optional soundscape is synthesized at runtime with the Web Audio API. It does not require pre-recorded audio files. The sound control remains off until the visitor enables it.

## Deployment

Fana Lake is a static website and can be hosted using GitHub Pages.

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select the `main` branch and `/ (root)` folder.
4. Save the configuration.

GitHub Pages will publish the site from the repository root. Since the entry point is `index.html`, no build command or output directory is needed.

## Browser Compatibility

Fana Lake requires WebGL2. If WebGL2 is unavailable or the browser cannot create the required renderer, the application displays a fallback message rather than attempting to run the scene.

Visual performance depends on the device's GPU, browser, and available WebGL capabilities. The optional audio experience also depends on browser support for the Web Audio API and user interaction to start playback.

## Contributing

Suggestions, bug reports, and improvements are welcome. For substantial changes, open an issue first to discuss the proposed work.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-change
   ```

3. Make and test your changes in a WebGL2-capable browser.
4. Commit and push your branch.
5. Open a pull request with a clear description of the change.

## License

No license is currently specified in this repository. Please contact the repository owner before reusing or redistributing the project.

---

<p align="center">
  Made with Love by <a href="https://github.com/Goutham990">Goutham Karamtoth</a>
</p>
