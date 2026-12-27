# Polestar carousel CSS

Open [index.html](index.html) in a browser with CSS scroll-driven animations.

## Understand the debug preview

The heading says “Tap to debug.” However, the debug overlay in [main.css](main.css) uses `opacity: calc(0.5 * var(--debug, 0))`, and neither project file changes `--debug`. Tapping the heading is not implemented as a toggle. To inspect the sprite alignment temporarily, set `--debug: 1` in DevTools and compare the translucent fixed overlay against the foreground carousel while scrolling. The overlay remains pointer-transparent.
