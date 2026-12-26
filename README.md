# Polestar carousel CSS

Open [index.html](index.html) to inspect the standalone carousel.

## Inspect the hidden slide heading

In [main.css](main.css), `h2` has `visibility: hidden` as well as `opacity: 0`. The `fade-in` keyframes animate opacity and translation but never visibility. If an item heading stays absent even at its midpoint, first inspect the visibility property; increasing keyframe opacity alone cannot reveal it. For a reusable demo, ensure the title stays readable without scroll-linked animation.
