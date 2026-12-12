# lidar-site

Static public site (plain HTML + CSS, no build step) about an independent LiDAR archaeology project.
Serves from the repo root, so it works directly on GitHub Pages (`.nojekyll` included).

Preview locally:

    python3 -m http.server 8642

then open http://localhost:8642.

## Content rules (heritage / looting risk)
- Only imagery of published, well-known sites or public benchmark data; never candidate or unverified finds.
- No coordinates, scale bars, axes, georeferenced files (KMZ, GeoTIFF, GeoJSON) or image metadata.
- Image files are named generically (`img/fig-NN.jpg`) and re-saved without EXIF.
- No email addresses or locations. Keep it that way when editing.

## Image sources
- `fig-01` to `fig-10`: tiles from the Chactun benchmark (Kokalj et al. 2023, CC BY 4.0); `fig-10` adds outlines of its published labels.
- `fig-11` to `fig-14`: NASA G-LiHT 2013 strip, our processing and the published Britton reference (CC BY 4.0).
