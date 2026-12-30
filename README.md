# polestar-carousel-car-css

Open [index.html](index.html) for the standalone browser demo.

## Add slide timelines as a matched set

[main.css](main.css) defines `timeline-scope` on body for `--carousel`, `--item-1`, and `--item-2`. The two list items name their own view timelines and the matching headings and markers bind to them via numbered selectors. A third item copied into the HTML will not automatically acquire a distinct named timeline or indicator animation. Extend the scope, list-item name, heading binding, and corresponding marker together; then inspect all three positions.

Source-level review; browser behavior not tested.
