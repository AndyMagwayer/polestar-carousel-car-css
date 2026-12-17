# polestar-carousel-car-css

Browser prototype. Source: [index.html](index.html), [main.css](main.css).

## Separate browser support from loading failures

The carousel styling binds effects to named timelines using `animation-timeline` and uses `animation-range` for marker transitions. If the images are present but motion does not follow scrolling, check whether the browser supports those declarations before debugging the sprite requests. Keep a static slide and usable navigation for unsupported browsers.
