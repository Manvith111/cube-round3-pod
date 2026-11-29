# Definitive UI Design System & Architecture Guide

> **CRITICAL DIRECTIVE FOR ALL AI AGENTS & DEVELOPERS:**
> When using this repository as a reference for UI/UX design, component styling, or frontend architecture, **DO NOT** use or reproduce any legacy designs (such as "space waves", neon green/cyan auroras, pixel stars, or brown neumorphism).
> 
> The **ONLY** official, production UI reference is located in **`web/`** (Next.js 16 + React 19 + Tailwind CSS v4).

---

## 1. Core Visual Aesthetic: Minimalist Monochrome Vesper.ai

The project adheres to a refined, high-end monochrome aesthetic inspired by Vesper.ai:

- **Dark Mode (Default & Primary)**:
  - Background: Pure Obsidian Black (`#000000`).
  - Text & Accents: Crisp Stark White (`#FFFFFF`).
  - Secondary / Muted Text: Neutral Muted Gray (`#9A9A9A` / `#64748B`).
  - Stat Values & Data Highlights: Crisp Light Gray (`#D8D8D8`).
  - Card & Container Borders: Ultra-subtle translucent white (`rgba(255, 255, 255, 0.14)` to `rgba(255, 255, 255, 0.18)`).
- **Light Mode**:
  - Background: Pure Brilliant White (`#FFFFFF`).
  - Text & Headings: High-contrast Deep Slate (`#0F172A`).
  - Secondary Text: Slate (`#334155` / `#64748B`).
  - Card & Container Borders: Subdued Slate (`rgba(148, 163, 184, 0.35)`).
- **Deprecated / Forbidden Elements**:
  - ❌ "Space waves" / Aurora Borealis (`#6BFF86`, `#00FFAA`, `#773C30`) shaders.
  - ❌ Pixel star animations (`background-pixel-stars.tsx`).
  - ❌ Heavy mud-brown or yellow-amber neumorphic skeuomorphism.
  - ❌ Saturated blue/green/purple default buttons.

---

## 2. Key Signature Components

### A. Interactive Physics Pull Cord (`pullcord`)
- **File**: [`web/components/ThemeToggle.tsx`](web/components/ThemeToggle.tsx)
- **Library**: `pullcord` + `pullcord/pullcord.css`
- **Behavior**: An authentic spring-physics pull cord anchored at the top right of the viewport. When clicked or dragged downward, it physically extends, triggers a smooth light/dark mode switch, and recoils with spring damping.
- **Tuning Configuration**:
  ```tsx
  <PullCord
    onPull={handlePull}
    pulled={isDark}
    ariaLabel="Toggle Light / Dark Mode"
    config={{
      gravity: 1250,   // tension / fall speed
      damping: 0.94,   // snappier retract
      iterations: 20,  // rope stiffness
      stretchMax: 26,  // pull travel past rest
    }}
  />
  ```

### B. Liquid Dynamic Background Shader
- **File**: [`web/components/BackgroundShader.tsx`](web/components/BackgroundShader.tsx)
- **Behavior**: A subtle, atmospheric background layer that sits behind all content (`z-index: 0`).
  - Features an inverted fluid video texture overlay (`mix-blend-mode: multiply` in light mode, `mix-blend-mode: screen` at `0.85` opacity in dark mode).
  - Three floating radial blurred gradient shades (`shade-1`, `shade-2`, `shade-3`) running 38s-50s smooth floating keyframe animations.
  - Generates luminous depth without ever obstructing text readability.

### C. Liquid Glassmorphic Cards & Containers
- **Files**: Used throughout [`web/app/pipeline/page.tsx`](web/app/pipeline/page.tsx) and [`web/components/ui/build-pipeline.tsx`](web/components/ui/build-pipeline.tsx).
- **Visual Pattern**:
  - Backdrop blur: `backdrop-blur-md` (or `backdrop-blur-xl`).
  - Dark Mode: `bg-black/60` or `bg-neutral-900/50`, `border border-white/15`, subtle top inset highlight `inset 0 1px 0 rgba(255, 255, 255, 0.12)`.
  - Light Mode: `bg-white/70`, `border border-slate-200/80`, soft shadow `0 6px 20px -2px rgba(15, 23, 42, 0.08)`.
  - Border radius: `rounded-3xl` (`24px` to `32px`).

### D. Three.js Industrial 3D Digital Twin
- **File**: [`web/components/ui/agentic-factory-3d.tsx`](web/components/ui/agentic-factory-3d.tsx)
- **Behavior**: An interactive WebGL/Three.js conveyor and robotic sorting cell. Displays real-time camera angles, stage station pods (Receiving, Prep, Pack, Returns, Recovery), and animated package routing.

### E. Automated Optical Vision Scanner Studio
- **File**: [`web/components/capture/CaptureStudio.tsx`](web/components/capture/CaptureStudio.tsx)
- **Behavior**: Full-featured optical capture studio with:
  - Live WebRTC camera feed & IP Camera proxy stream.
  - Canvas-based laser barcode scanner HUD with motion detection.
  - Automated barcode decoding (`BarcodeDetector` API) and instant catalog lookup.
  - Snapshot persistence and stage routing.

---

## 3. Typography & Hierarchy

- **Primary Headings**: `Plus Jakarta Sans` or italicized `Instrument Serif` for hero titles.
- **Body & Controls**: `Inter` / `DM Sans` / `Geist` (`13px` - `15px`, clean tracking).
- **Technical & Metadata**: Monospace (`ui-monospace`, `Consolas`, tabular numbers).
- **Action Buttons (`.neu-btn-highlight`)**:
  - Dark Mode: Stark white pill with sharp black text (`bg-white text-black font-extrabold`).
  - Light Mode: Deep slate gradient with white text (`bg-slate-900 text-white`).

---

## 4. Quick Reference Directory Structure

```text
web/
├── app/
│   ├── layout.tsx              # Root layout mounting UniversalHeader, ThemeToggle, BackgroundShader
│   ├── page.tsx                # Hero landing page (Vesper monochrome layout)
│   ├── globals.css             # Tailwind v4 theme tokens, glassmorphism utilities, dark mode rules
│   ├── pipeline/page.tsx       # Main Pipeline Studio (3D Factory Twin + Live Stage Trace)
│   └── api/                    # Backend API proxy endpoints (IP cam, pipeline runs, catalog)
├── components/
│   ├── BackgroundShader.tsx    # Liquid atmospheric fluid background
│   ├── ThemeToggle.tsx         # Interactive physics pullcord theme switcher
│   ├── UniversalHeader.tsx     # Frosted glass navigation header
│   ├── capture/
│   │   ├── CaptureStudio.tsx   # Optical camera scanner studio with laser HUD
│   │   ├── CameraSettings.tsx  # Local device & IP cam configuration modal
│   │   └── useMotionDetect.ts  # Real-time frame differencing hook
│   └── ui/
│       ├── agentic-factory-3d.tsx # Three.js 3D factory twin
│       └── build-pipeline.tsx     # Interactive stage trace rail
```

Any downstream AI agent referencing this codebase should consult **`web/`** and **`UI_REFERENCE.md`** exclusively.
