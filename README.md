# polestar-carousel-car-css

Open [index.html](index.html) for the standalone browser demo.

## Separate slide positions from sprite ownership

The two `<li>` elements in [index.html](index.html) contain headings, not individual car images. The visible sprite is a single positioned image after the scroller, with a second copy in the debug layer. To replace the car imagery per slide, choose an individual-image layout or rebuild the shared sprite strip deliberately; replacing the contents of a list item alone will not change the displayed car.

Source-level review; browser behavior not tested.
