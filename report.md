# 6J0 Aviation Weather
*Experimental - Verify official sources*
Base time 17:00 EST Sat Dec 5.
Generated 17:13 EST. Winds kt, directions TRUE (magnetic = true + 7°). Sunset 17:15.

## Now
- **Wind (est.)** WSW 256° at **5 kt**, gust/peak est. **8 kt** — speed = mean of KCAE/KCUB/KAIK/KAGS obs (estimate); direction = KCAE/KCUB METAR distance-weighted vector average.
- RC Winds Lexington County Airport: **unavailable this run**.
- Feels-like next 6 h: no heat index/wind chill (wind chill only below 50 °F, heat index from 80 °F)
- Rwy 18: headwind 0, crosswind 5 R · Rwy 36: headwind -0, crosswind 5 L (sustained).
- Temp/dew **77/63 °F** (KCAE/KCUB obs; 6J0 sensor broken) · Altimeter 30.08 · **DA 1760 ft** · KCAE sky FEW035 SCT250

## Next 6 h

| Time | Wind | Gust | Rwy 36 HW / XW | Temp/Dew °F | DA ft | Mix ft AGL | Sky % | Ceiling | Decay chk |
|---|---|---|---|---|---|---|---|---|---|
| 17:00 (obs/est) | 256° 5 | 8 | -0 / 5 L (g 8 L) | 77/63 | 1760 | 950 | 25 | none | 3 |
| 18:00 | 263° 3 | 7 | 0 / 3 L (g 7 L) | 72/65 | 1490 | 530 | 32 | none | 2 |
| 19:00 | 268° 2 | 5 | 0 / 2 L (g 5 L) | 68/66 | 1250 | 450 | 20 | none | 1 |
| 20:00 | 265° 1 | 5 | 0 / 1 L (g 5 L) | 66/65 | 1110 | 460 | 18 | none | 1 |
| 21:00 | 266° 1 | 4 | 0 / 1 L (g 4 L) | 64/64 | 970 | 440 | 16 | none | 1 |
| 22:00 | 272° 1 | 4 | 0 / 1 L (g 4 L) | 63/63 | 890 | 440 | 20 | none | 1 |
| 23:00 | 280° 0 | 4 | 0 / 0 (g 3 L) | 62/62 | 820 | 440 | 34 | none |  |

**Outlook:** wind W–W 0–3 kt, peak gust ~7 kt around 18:00. Max 36 crosswind 3 kt sustained / 7 kt gust. DA up to 1760 ft.

## Winds aloft (ft MSL) — speed kt, true dir, temp °C; **bold** = flagged
| ft MSL | 17:00 | 18:00 | 19:00 | 20:00 | 21:00 | 22:00 | 23:00 |
|---|---|---|---|---|---|---|---|
| 12000 | 31 kt 278° +5°C | 29 kt 280° +5°C | 26 kt 281° +5°C | 25 kt 284° +5°C | 22 kt 284° +5°C | 21 kt 287° +5°C | 20 kt 286° +5°C |
| 10500 | 33 kt 275° +6°C | 32 kt 276° +6°C | 28 kt 281° +7°C | 26 kt 287° +7°C | 22 kt 290° +7°C | 20 kt 293° +6°C | 19 kt 292° +6°C |
| 9000 | 31 kt 274° +7°C | 31 kt 277° +8°C | 25 kt 281° +8°C | 23 kt 288° +8°C | 19 kt 296° +8°C | 17 kt 299° +7°C | 18 kt 298° +8°C |
| 7500 | 26 kt 274° +9°C | 26 kt 278° +10°C | 20 kt 281° +9°C | 17 kt 283° +9°C | 15 kt 291° +9°C | 13 kt 295° +9°C | 14 kt 295° +10°C |
| 6000 | 20 kt 273° +12°C | 20 kt 278° +12°C | 16 kt 281° +12°C | 13 kt 279° +12°C | 11 kt 279° +12°C | 9 kt 281° +11°C | 9 kt 279° +12°C |
| 4500 | 15 kt 270° +15°C | 16 kt 277° +16°C | 15 kt 282° +15°C | 13 kt 284° +15°C | 11 kt 279° +15°C | 9 kt 276° +14°C | 9 kt 269° +14°C |
| 3000 | 13 kt 268° +18°C | 14 kt 273° +18°C | 15 kt 281° +19°C | 15 kt 284° +18°C | 14 kt 283° +18°C | 13 kt 284° +18°C | 13 kt 280° +18°C |
| 1500 | 12 kt 270° +22°C | 12 kt 271° +22°C | 13 kt 271° +22°C | **13 kt 274° +22°C** (inversion) | **13 kt 272° +22°C** (inversion) | **12 kt 282° +22°C** (inversion) | **11 kt 285° +21°C** (inversion) |
| Surface 452' | 5 kt 256° G8 +25°C | 3 kt 263° G7 +22°C | 2 kt 268° G5 +20°C | 1 kt 265° G5 +19°C | 1 kt 266° G4 +18°C | 1 kt 272° G4 +17°C | 0 kt 280° G4 +17°C |
Flags: 20:00 1500 ft: inversion; 21:00 1500 ft: inversion; 22:00 1500 ft: inversion; 23:00 1500 ft: inversion
Method: noaa_hrrr pressure-level profile at 6J0 (NOAA HRRR GRIB2 direct from NOAA, bilinear to 6J0), u/v/T linearly interpolated in height (geopotential, MSL); model only (CAE FB winds aloft retired 2026-11-03). Flags: arrow yellow ≥25 kt, red ≥35 kt; shear = vector difference ≥20 kt vs the level below, ≥35 kt vs the surface, or direction change ≥60° with both ≥10 kt; inversion = ≥2 °C warmer than the level/surface below; anomaly = layer lapse >3.5 °C/1000 ft between aloft levels or ≥20 °C from ISA.

## Method & sources
- Wind = ½ NWS gridpoint (6J0) + ½ mean of NBM/LAMP sustained wind at KCAE, KCUB, KAIK, KAGS. Gust = mean of NWS grid gust, the 4-station gust fit, and (17:00–21:00) 4.7+0.61·KCAE; ≥ wind+3. Decay column = sunset wind-decay model (sanity check only, ⚠ = differs >3 kt).
- Components (table and 6J0 Runway winds panel): true runway headings 171°/351° with true winds (≡ 178°/358° magnetic). XW R/L = wind from the right/left of the landing aircraft. DA uses forecast T/Td and current KCAE/KCUB altimeter 30.08 held constant (moist-air density: station pressure from the altimeter, Buck vapour pressure from Td; winds-aloft cells use the model level pressure and T/Td; surface cell = this DA).
- KCAE webcam (EarthCam live stream): ok (VM): 1920x1080, captured 17:09 EST
- WPC Day 1 national forecast chart: ok; details from map.php
- FAA SEAMS stadium TFRs (NOTAM 0/0367): ok: 4 events within 90 nm; venues: FAA AIS Stadiums (live, cached 2026-12-05T15:11Z)
- GOES-19 GLM FED+GeoColor (STAR CDN): ok: 20263392201 2400x2400 crop (910, 318, 1772, 866)
- METAR (aviationweather.gov): ok: KAGS, KAIK, KCAE, KCUB
- KCAE METAR today (hi/lo so far): ok: 21 reports since midnight
- KCAE NEXRAD L2 + GLM (radar_panel.py): KCAE KCAE20261205_220158_V06 0.5deg, GLM 46 files, 0 flashes, 9.2s
- TAF KCAE/KAGS: ok
- TAF KCAE cloud layers (json): ok
- NOAA HRRR pressure levels: ok: model noaa_hrrr cycle 2026-12-05T21:00Z f00-f09 (noaa-hrrr-bdp-pds.s3.amazonaws.com; 375 MB, 4.7 s, cache hits 0)
- NWS gridpoint raw: ok: https://api.weather.gov/gridpoints/CAE/58,51 (updated 2026-12-05T18:21:35+00:00)
- GFS LAMP (NOMADS lavtxt): ok: 2026-12-05 2130Z cycle
- NBM NBH text (NOMADS): ok: 2026-12-05 21Z cycle
- RC Winds Lexington County Airport 5-min: FAILED: stale: latest row 2026-11-23 15:50 EST (17364 min old)
- AWC G-AIRMET Tango LLWS/TURB-LO: ok
- WeatherNext 3 PoP (6J0, derived from 1 h precip percentiles): ok: 5 hour bins from 6J0_wn_20261204_12Z_full.csv, 6J0_wn_20261205_00Z_full.csv, 6J0_wn_20261205_12Z_full.csv

```
TAF KAGS 051734Z 0518/0618 28008KT P6SM SCT025 BKN045 
  FM052200 VRB04KT P6SM SCT050 BKN250 
  FM060600 00000KT 2SM BR SCT003 BKN007 
  FM061500 15005KT P6SM SCT015 BKN045
TAF KCAE 051734Z 0518/0618 27009KT P6SM SCT025 BKN045 
  FM052200 26005KT P6SM SCT050 BKN250 
  FM060600 00000KT 2SM BR SCT003 BKN007 
  FM061500 14005KT P6SM SCT015 BKN045
```
