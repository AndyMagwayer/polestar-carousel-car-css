# polestar-carousel-car-css

Open [index.html](index.html) for the standalone CSS demo.

## Treat slide markers as indicators, not controls

The two spans inside `.product-carousel__markers` in [index.html](index.html) are presentational markers; they are not buttons or links. [main.css](main.css) animates each marker's opacity from its item timeline. To make a marker selectable, provide named controls connected to the corresponding slide rather than relying on the visual indicator alone.
