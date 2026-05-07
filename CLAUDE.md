# IF·LAB — Brand & Code Guidelines

A single-page logo visualizer for the University of Oregon IF Lab. Aesthetic is **editorial minimalism**: heavy negative space, restrained palette, typography-led.

## Brand voice
- Quiet, precise, scientific. Never decorative for its own sake.
- Wordmark is `IF·LAB` with a middle-dot separator; subtitle in small caps.
- One idea per screen. The logo is the subject; everything else is chrome.

## Visual system

### Palette (CSS custom properties — see `:root`)
| Token         | Dark              | Light             | Use                          |
|---------------|-------------------|-------------------|------------------------------|
| `--bg`        | `#0a0a0a`         | `#f5f5f7`         | Page background              |
| `--fg`        | `#f5f5f7`         | `#0a0a0a`         | Primary text                 |
| `--fg-dim`    | 55% fg            | 60% fg            | Secondary text, idle buttons |
| `--fg-mute`   | 35% fg            | 40% fg            | Captions, meta               |
| `--line`      | 8% fg             | 8% fg             | Hairline borders             |
| `--accent`    | `--fg`            | `--fg`            | Pressed state (inverted)     |

No additional hues. Color comes from the logo and momentary glitch state only.

### Typography
- System sans stack: `-apple-system, BlinkMacSystemFont, 'Inter', 'Segoe UI', Roboto, sans-serif`.
- Sizes: 11px (meta/caption), 12px (controls), 14px (brand mark).
- Tracking: 0.04em body, 0.18–0.22em uppercase labels.
- Uppercase only for meta/labels. Mark uses small caps weight 600.

### Layout
- Single fixed `#app` grid: `auto / 1fr / auto` rows (header / stage / footer).
- Page padding: `24px 32px` desktop, `16px 18px` ≤640px.
- Logo sized `min(38vw, 320px)` so it never crowds the chrome.
- Controls live in a single pill-shaped toolbar bottom-left; credits bottom-right.

### Motion
- Easing: `cubic-bezier(0.25, 0.46, 0.45, 0.94)` (`--ease`).
- Idle float: low-amplitude sine on translate + subtle 3D tilt.
- Theme transition: 0.6s cross-fade on `background-color` + `color`.
- Respect `prefers-reduced-motion`.

### Components
- **Buttons**: ghost by default (transparent + dimmed text). Pressed = inverted (`--accent` fill, `--accent-ink` text). `aria-pressed` is the source of truth for state.
- **Toolbar**: 1px hairline border, `border-radius: 999px`, backdrop-blur.
- **Particles**: 1–3px white dots drifting upward; ambient, never the focus.

## Code conventions
- Single file `index.html`, no build step.
- Vanilla JS in an IIFE; no frameworks.
- State lives in one `state` object; derived UI via `aria-pressed` toggling.
- Use Pointer Events (not mouse) for drag.
- Use CSS custom properties for theming — never inline `style.background` swaps.
- Prefer `transform` and `opacity` for animation (compositor-friendly).
- Particles are DOM nodes (small count); cap with `Math.random() < 0.04` per frame.
