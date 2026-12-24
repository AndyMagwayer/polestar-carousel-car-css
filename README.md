# polestar-carousel-car-css

Open [index.html](index.html) for the standalone CSS demo.

## Inspect the custom cursor coordinates

In [`main.css`](main.css), the floating cursor reads `--x` and `--y` to calculate its fixed position, but [`index.html`](index.html) does not include a script or inline assignments that update these coordinates. The hover selector sets visibility and hides the native cursor. If the cursor appears missing or misplaced, inspect those properties before modifying the carousel's scrolling; keep the normal pointer available until tracking is implemented.
