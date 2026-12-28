# Polestar-style product carousel

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Sprite crop depends on image proportions

The foreground image uses `object-fit: cover` and animates horizontal `object-position` from 0% to 100%. A replacement image with the same 16:9 ratio as the surrounding carousel has no horizontal cover overflow at all, so the position animation cannot expose different crops. When replacing the sprite, keep a wider horizontal strip and check the first and last frames before tuning the number of steps.
