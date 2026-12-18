# polestar-carousel-car-css

Browser prototype. Source: [index.html](index.html), [main.css](main.css).

## Diagnose a blank frame before changing keyframes

[index.html](index.html) uses the same remotely loaded sprite image for both items. If both cars are blank, check whether that shared request succeeded before changing the scroll animation. If only one item is blank, compare its independent crop and position rules in [main.css](main.css).
