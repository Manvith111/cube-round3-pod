# Production Web Console (`web/`)

The official production frontend for the Cube Round 3 Commerce Pod.

## Highlights
- **Vesper.ai Monochrome Glassmorphic UI**: Ultra-clean monochrome palette (`#000000` / `#FFFFFF`), glassmorphic panels (`backdrop-blur-md`), and high typographic contrast.
- **Interactive Physics Pull Cord**: Spring-physics pull cord (`pullcord`) for theme toggling anchored at the top right.
- **Dynamic Fluid Background Shader**: Atmospheric liquid shader backdrop (`BackgroundShader.tsx`).
- **Three.js Industrial Digital Twin**: Interactive 3D robotic cell and conveyor visualizer (`agentic-factory-3d.tsx`).
- **Autonomous Optical Camera Studio**: Live WebRTC/IP camera streaming, laser barcode scanner HUD, and motion detection (`CaptureStudio.tsx`).

## Running Locally

```bash
npm install
npm run dev
```

Runs on [http://localhost:3000](http://localhost:3000).

For full design specifications, see [`../UI_REFERENCE.md`](../UI_REFERENCE.md).
