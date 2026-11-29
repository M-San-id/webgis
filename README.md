# WebGIS 2D-3D Inventaris Bangunan (UAV Orthophoto + Point Cloud)

Final Project SGT. Peta 2D (Leaflet) menampilkan orthophoto, objek hasil segmentasi dengan atribut tinggi dari nDSM, dan kepadatan bangunan per grid 50 m. Point cloud terklasifikasi ditampilkan 3D di Potree. `cesium3d.html` adalah tambahan opsional berupa bangunan hasil ekstrusi.

**AOI:** Tiles D1, orthophoto dan point cloud IKN
**Kelompok:** Fiorenza Khansa Safiudin, Nuha Najla Firdausya Syah, Alfitri Nurqalbi, Mulang Rahmadani Warmanto

## Menjalankan

Butuh Python 3, browser modern, dan internet (Leaflet, basemap OSM, dan Cesium dimuat online). Halaman tidak bisa dibuka dengan klik ganda, jadi pakai server lokal:

```
cd 05_webgis
python -m http.server 8000
```

- Peta 2D: http://localhost:8000/index.html
- Point cloud 3D: http://localhost:8000/potree3d.html
- Bangunan 3D (opsional): http://localhost:8000/cesium3d.html

## Isi folder

- `data/` : `obj_terintegrasi.geojson`, `grid_bld.geojson` (EPSG:4326)
- `tiles/ortho/` : tile XYZ orthophoto, zoom 16 sampai 19
- `pointclouds/aoi/` : hasil PotreeConverter 2.x
- `build/`, `libs/` : paket rilis Potree 1.8.x

## Layer

Orthophoto UAV, OpenStreetMap, segmentasi + atribut 3D (klik objek untuk popup, panel query untuk menyorot bangunan menurut tinggi minimal), kepadatan bangunan (`kdb_persen`), dan point cloud per kelas (ground, vegetation, building).

Pengolahan dikerjakan di CRS terproyeksi yang sama, lalu direproyeksi ke EPSG:4326 saat ekspor GeoJSON. Data lengkap dan tabel `provenance` ada di `sgt_data.gpkg`.

## Catatan

Di Cesium, bangunan diekstrusi dari ketinggian 0 karena beda acuan geoid dan ellipsoid.

## Kredit dan bantuan AI

QGIS, CloudCompare, Orfeo Toolbox, Leaflet, Potree, CesiumJS, OpenStreetMap, Python. Panduan kerja dan kerangka kode web dibantu Claude (Anthropic); pengolahan data, parameter, dan laporan dikerjakan kelompok. Tidak memakai model pretrained.