# polestar-carousel-car-css

## Isolate the CSS animation layers

In [main.css](main.css), `scrub`, `fade-in`, `indicator` and `roll` are separate animations. `roll` uses `steps(99)`, unlike the linear `scrub`. If the roll looks stepped while the scrub looks smooth, check that timing function before changing the page's scroll behavior.
