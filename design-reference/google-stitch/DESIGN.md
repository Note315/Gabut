# Design System & Notes (Google Stitch Reference)

This document holds shared design rules, tokens, and integration notes for translating Google Stitch exports into Astro components.

## Current Project Tokens

- **Background**: `#010101` (`--bg`)
- **Surface**: `#121212` (`--surface`)
- **Surface Alt**: `#1a1a1a` (`--surface2` / `--surface-alt`)
- **Text**: `#FFFFFF` (`--text`)
- **Muted Text**: `#A7A7A7` (`--muted`)
- **Accents**:
  - Cyan: `#25F4EE` (`--cyan`)
  - Pink: `#FE2C55` (`--pink`)
- **Fonts**:
  - Sans: `'Space Grotesk', sans-serif` (`--font-sans`)
  - Mono: `'Space Mono', monospace` (`--font-mono`)

## Integration Rules

- Keep raw Google Stitch HTML exports in `design-reference/google-stitch/pages/`.
- Keep Stitch reference assets (screenshots, exported mocks, raw SVGs) in `design-reference/google-stitch/assets/`.
- Move only production-ready assets into `public/` (`images/`, `icons/`, `fonts/`) or `src/assets/`.
- Translate each Stitch section into modular Astro components under `src/components/`.
