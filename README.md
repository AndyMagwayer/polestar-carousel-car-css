# polestar-carousel-car-css

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Scope marker animation to the carousel

The `span` and `span:nth-of-type(...)` selectors in [main.css](main.css) are global. The two indicator spans in the current HTML are the intended targets, but a new caption or badge span elsewhere could inherit the scroll animation. When embedding the carousel, scope these selectors to `.product-carousel__markers` so unrelated spans retain their own opacity and animation. Suggested check: add a text badge outside the carousel and confirm scrolling does not animate it.

Source-level review; browser behavior not tested.
