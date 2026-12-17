# Swat River flood, August 2025: exposure map from Sentinel-1/2 + machine learning

On 15 August 2025, cloudbursts sent the Swat River (Khyber Pakhtunkhwa, Pakistan) into high flood. This project maps the flood's footprint along the Mingora–Kalam valley:

- Sentinel-1 radar and Sentinel-2 optical imagery, processed through **openEO** on the Copernicus Data Space,
- a **Random Forest** classifier trained on weak labels: dry, flood water, debris/scour,
- an overlay with land cover, summarised per 5 km river reach.

**Live site:** https://swat-flood-exposure-2025.vercel.app

> **Status: v2, validated.** 26 of the 35 buildings UNOSAT confirmed damaged (WorldView-1, 21 Sep 2025) lie inside the flood map, which flags only 0.75 % of the area UNOSAT examined (about 98× better than chance). Agreement with UNOSAT's flood extent: F1 0.54 (precision 0.87). Population/building exposure is next.

## Key results (v2)
| | Value |
|---|---|
| Flood-affected valley floor | 4.81 km² (481 ha) |
| Flood debris / scour  ·  flood water still present | 441 ha  ·  40 ha |
| UNOSAT damaged buildings inside the map | **26 of 35** (74 %), about 98× chance |
| vs UNOSAT flood extent (flood-affected class) | F1 0.54 · precision 0.87 · recall 0.39 |
| Cropland hit | 211 ha |
| Most affected reaches | Mingora (174 ha), Khwazakhela (173 ha over three reaches) |

The flood left mostly debris and scoured ground rather than standing water: debris and scour cover about 11× more land than open water. "Water only" scores F1 0 against UNOSAT because, by 20 Aug, UNOSAT's flood extent is flood-affected land, while the model's water there is the normal channel.

## Method
1. **Scene search:** the CDSE OData catalogue picks the first Sentinel-1 pass (15 Aug, orbit 100), the pre-event passes on the same orbit, and the clearest Sentinel-2 date (20 Aug).
2. **openEO:** terrain-corrected σ⁰ backscatter, SCL cloud-masked medians, Copernicus DEM and ESA WorldCover, aligned to a 20 m UTM 43N grid.
3. **Valley-floor mask:** slope ≤ 15° and ≤ 25 m above the local valley bottom (HAND proxy).
4. **Random Forest:** 200 trees on 14 radar, optical and terrain features, with 2 km spatial blocks held out for testing.
5. **Validation:** UNOSAT layers (FL20250818PAK) from its public map service, scored inside UNOSAT's analysis extent.
6. **Exposure:** WorldCover per reach; exports as GeoTIFF, GeoJSON and JSON.

## Limitations
- The 100 % held-out score only shows that the model reproduces its rule-based labels. It is **not** an accuracy; the UNOSAT tests are.
- 35 damaged buildings is a small sample.
- Flash floods drain fast, so the water area is a lower bound.
- Population and OSM exposure are not yet counted (servers unreachable from the processing environment).
- The 30 m DEM is coarse in the upper gorges.

## Files
- `index.html`: project page
- `notebook.html`: the executed notebook with all outputs
- `Swat_Flood_Exposure_Sentinel_ML.ipynb`: the notebook (Geoversity hub, `python38` kernel, free CDSE account)
- `assets/`: report PDF and figures

Data: Copernicus Sentinel-1/2 (ESA), Copernicus DEM GLO-30, ESA WorldCover. Author: Mati ul Rehman.
