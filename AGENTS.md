# AGENTS.md — Repository Guidance for AI Agents

## 1. Frontend & UI Reference Directive

When working on UI components, layouts, or referencing this project for another application:
- **Sole Production Frontend**: `web/` (Next.js 16 App Router + React 19 + Tailwind CSS v4).
- **Design System Reference**: Always read [`UI_REFERENCE.md`](./UI_REFERENCE.md).
- **Design Language**:
  - **Aesthetic**: Minimalist Monochrome Vesper.ai aesthetic.
  - **Palette**: Pure Obsidian Black (`#000000`) with Stark White (`#FFFFFF`) in dark mode; Pure White (`#FFFFFF`) with Deep Slate (`#0F172A`) in light mode.
  - **Theme Toggle**: Spring-physics pull cord ([`web/components/ThemeToggle.tsx`](./web/components/ThemeToggle.tsx) using `pullcord`).
  - **Background**: Liquid atmospheric shader ([`web/components/BackgroundShader.tsx`](./web/components/BackgroundShader.tsx)).
  - **Card Containers**: Glassmorphism (`backdrop-blur-md`, subtle translucent borders `border-white/15`, `rounded-3xl`).
- **NEVER use or recreate legacy styles**:
  - Do NOT generate "space waves", cosmic green/cyan auroras (`#6BFF86`, `#00FFAA`, `#773C30`), or pixel star grids.
  - Any reference in older commits to `ui/experiments/shyam-web` has been completely purged and replaced by `web/`.

---

## 2. Architecture & Backend

- Orchestrator: `orchestration/orchestrator.py`
- Five agent stages:
  1. `agents/receiving/` (Receiving Manager)
  2. `agents/prep/` (Prep Manager)
  3. `agents/pack/` (Pack Manager)
  4. `agents/returns/` (Returns Manager)
  5. `agents/recovery/` (Recovery Manager)
- Local Python API Server: `ui/server.py`
- Shared contracts: `shared/models.py`
