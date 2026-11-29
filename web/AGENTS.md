<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# UI Design System & Styling Rules

1. **Definitive UI Architecture**: This Next.js app in `web/` is the sole production frontend for the project.
2. **Visual Aesthetic**:
   - Vesper.ai Minimalist Monochrome (`#000000` / `#FFFFFF` in dark mode, `#FFFFFF` / `#0F172A` in light mode).
   - Glassmorphic translucent cards (`backdrop-blur-md`, subtle `border-white/15`, `rounded-3xl`).
   - Interactive physics pull cord (`pullcord` in `components/ThemeToggle.tsx`).
   - Liquid fluid background shader (`components/BackgroundShader.tsx`).
   - Three.js 3D factory twin (`components/ui/agentic-factory-3d.tsx`).
   - Optical camera capture studio with laser scanner HUD (`components/capture/CaptureStudio.tsx`).
3. **Strictly Prohibited**:
   - Never reintroduce old "space waves", green/cyan aurora shaders, or pixel stars.
   - For all design specs and tokens, refer to `../UI_REFERENCE.md`.

