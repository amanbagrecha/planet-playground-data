# Planet Playground data

Files the Planet Playground lesson opens straight from the web. The GeoTIFFs are Cloud-Optimized, so a web page reads only the parts it shows. The GeoJSON files are small enough to read whole.

## bangalore-1923.tif

Survey of India sheet 57 H, Bangalore, 1923 (1:253,440).

- Scan: [File:57 H Bangalore (1923).jpg](https://commons.wikimedia.org/wiki/File:57_H_Bangalore_(1923).jpg) on Wikimedia Commons.
- Placed on the globe on [Wikimaps Warper, map 7413](https://warper.wmflabs.org/maps/7413), then saved as a JPEG-compressed COG in EPSG:4326.
- Public domain in India and the United States (PD-India, PD-US-expired).

## amravati-farms.geojson

Ten crop fields near Amravati, Maharashtra (around 76.99 E, 20.86 N), drawn by hand on high-resolution SPOT images for 2016. They are the ten largest fields of that dataset inside the box 76.966 to 77.009 E, 20.853 to 20.878 N.

- Columns: `farm` (1 to 10, largest first), `ftw_id` (the field's id in the source file), `area_m2`.
- Source: `boundaries_india_2016.parquet` in [kerner-lab/fields-of-the-world-india](https://source.coop/kerner-lab/fields-of-the-world-india) on Source Cooperative, from Sherrie Wang, Francois Waldner and David B. Lobell (2022), 10,000 Crop Field Boundaries across India, Zenodo, https://doi.org/10.5281/zenodo.7315090.
- License: CC-BY-4.0.

## amravati-fields-2025.geojson

Every field of at least 2,000 m² that the Fields of The World model found in 2025 inside the box 76.968 to 77.006 E, 20.855 to 20.876 N: 258 fields around the ten farms above.

- Columns: `field` (1 to 258, north to south), `area_m2`, `confidence` (the model's mean confidence).
- Source: `2025_N20E076.parquet` in [ftw/global-field-boundaries](https://source.coop/ftw/global-field-boundaries) on Source Cooperative, the Fields of The World global field boundary map for 2024 and 2025.
- License: CC-BY-4.0.

## railways-far.pmtiles

The railways of the whole world for maps zoomed out (zoom 0 to 7), drawn by the lesson until Overture's own railways take over at zoom 8.

- One layer, `railways`, with columns `rank` (Natural Earth's scalerank), `electric` and `tracks`. Each line first appears at zoom `rank - 4`, simplified to about half a pixel at each zoom.
- Source: `ne_10m_railroads.geojson` in [nvkelso/natural-earth-vector](https://github.com/nvkelso/natural-earth-vector), Natural Earth's 1:10m railroads.
- License: public domain (Natural Earth).

## apps/

Planet Playground, the lesson itself, and the seven Fused Render apps of the RVCE session as `.fused` files, with who made each one. See [apps/README.md](apps/README.md).
