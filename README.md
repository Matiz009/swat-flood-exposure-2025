# Swat River flood, August 2025: exposure map from Sentinel-1/2 + machine learning

On 15 August 2025, cloudbursts sent the Swat River (Khyber Pakhtunkhwa, Pakistan) into high flood. This project maps the flood's footprint along the Mingora–Kalam valley:

- Sentinel-1 radar and Sentinel-2 optical imagery, processed through **openEO** on the Copernicus Data Space,
- a **Random Forest** classifier trained on weak labels: dry, flood water, debris/scour,
- an overlay with land cover, summarised per 5 km river reach.

**Live site:** https://swat-flood-exposure-2025.vercel.app

> **Status: v1.** These are real results. Independent validation against UNOSAT (FL20250818PAK) and population/building exposure are built into the notebook and come in the next run.

## Key results (v1)
| | Value |
|---|---|
| Flood-affected valley floor | 4.97 km² (497 ha) |
| Flood debris / scour | 451 ha |
| Flood water still present | 46 ha |
| Cropland hit | 218 ha |
| Most affected reaches | Mingora (178 ha), Khwazakhela (180 ha combined) |

The flood left mostly debris and scoured ground rather than standing water: debris and scour cover about 10× more land than open water.

## Method
1. **Scene search:** the CDSE OData catalogue picks the first Sentinel-1 pass (15 Aug, ascending) and the clearest Sentinel-2 date (20 Aug).
2. **openEO:** terrain-corrected σ⁰ backscatter, SCL cloud-masked medians, Copernicus DEM and ESA WorldCover, aligned to a 20 m UTM 43N grid.
3. **Valley-floor mask:** slope ≤ 15° and ≤ 25 m above the local valley bottom (HAND proxy).
4. **Random Forest:** 200 trees on 14 radar, optical and terrain features, with 2 km spatial blocks held out for testing.
5. **Exposure:** WorldCover per reach; exports as GeoTIFF, GeoJSON and JSON.

## Limitations
- The 100 % held-out score only shows that the model reproduces its rule-based labels. It is **not** an independent accuracy.
- Flash floods drain fast, so the water area is a lower bound.
- The pre-event radar median mixes two ascending orbits.
- The 30 m DEM is coarse in the upper gorges.

## Files
- `index.html`: project page
- `notebook.html`: the executed notebook with all outputs
- `Swat_Flood_Exposure_Sentinel_ML.ipynb`: the notebook (Geoversity hub, `python38` kernel, free CDSE account)
- `assets/`: report PDF and figures

Data: Copernicus Sentinel-1/2 (ESA), Copernicus DEM GLO-30, ESA WorldCover. Author: Mati ul Rehman.
