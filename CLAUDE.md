# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at http://localhost:3000
npm run build     # Build to ./build/
```

There are no test or lint scripts configured.

## Architecture

This is a single-page React + TypeScript app built with Vite. All game logic lives in `src/App.tsx` — there is no routing, no state management library, and no backend.

**Key files:**
- `src/App.tsx` — the entire game: state (`boxes`, `score`, `gameEnded`), `initializeGame`, `openBox`, and render logic
- `src/components/ui/` — shadcn/ui component library (Radix UI primitives + Tailwind); treat these as read-only primitives
- `src/components/figma/ImageWithFallback.tsx` — utility image component
- `src/assets/` — chest images (`treasure_closed.png`, `treasure_opened.png`, `treasure_opened_skeleton.png`, `key.png`)
- `src/audios/` — sound effects (`chest_open.mp3`, `chest_open_with_evil_laugh.mp3`)
- `src/styles/globals.css` and `src/index.css` — global styles

**Game logic summary:**
- 3 treasure boxes, one randomly assigned `hasTreasure: true` on init
- Opening a treasure box: +$100; opening a skeleton box: -$50
- Game ends when the treasure box is found OR all boxes are opened
- Animations use `motion/react` (Framer Motion)

**Path alias:** `@` resolves to `./src` (configured in `vite.config.ts`).

**Build output:** `./build/` (not `./dist/`).
