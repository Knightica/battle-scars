# ShortPixel Image Optimizer

**Use for:** image compression and WebP/AVIF delivery on WordPress.
**Status:** Active (inherited)

**TL;DR:** Settings are one serialized option, `spio_settings`. WebP files only exist for images optimized while `createWebp` was on; delivery is a separate switch. On nginx-only hosts use picture-tag delivery, not .htaccess.

## Setup & access

- Option `spio_settings`: `createWebp`, `createAvif`, `deliverWebp` (0 off, 1 global output-buffer `<picture>` rewrite, 2 WordPress content filters only, 3 .htaccess/no front-end change), `useCDN`, `png2jpg`.

## Scars & gotchas

- **WebP existed for old uploads only and was never served** - `createWebp` had been off for two years and `deliverWebp` was 0, so nearly 2,000 recent images had no WebP at all. Regenerating through ShortPixel costs API credits; Imagick on the server (`image.jpg` to `image.jpg.webp`, quality 80, keep the original when the WebP is larger) converted about 2,800 files for free, and ShortPixel's picture delivery picks them up: it accepts both `image.webp` and `image.jpg.webp`.

- **Picture delivery covers `<img>` only** - CSS background images (Elementor) are not touched; handle them in the builder's CSS generation (see Ecommerce/elementor.md).

## Conclusions / best practices

- Read `spio_settings` before changing anything: creation and delivery are separate switches, so check both.
- On nginx-only hosts deliver through picture tags (`deliverWebp` 1 or 2), not .htaccess (3), and convert old uploads server-side instead of paying credits.
