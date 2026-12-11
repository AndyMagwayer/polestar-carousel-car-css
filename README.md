# Polestar-Style Car Carousel

A product-carousel interface study with slide indicators, a custom cursor element and a debug control.

**Open the demo.** Open [`index.html`](index.html) in a browser. Keep the sibling styles, scripts and assets with the page.

**What to try.** Try the visible slide indicators; the debug control belongs to the demo itself.

**Project files.** [`main.css`](main.css).

## Keep debug controls out of the slide markup

[`index.html`](index.html) distinguishes `.product-carousel`, `.product-carousel__markers`, `.custom-cursor`, and `.debug`. When comparing a layout change, first check the slide markers, then inspect the debug control separately. The custom cursor is a presentation layer, not part of the slide content.
