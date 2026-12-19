# 6J0 Aviation Weather
*Experimental - Verify official sources*
Base time 17:00 EST Sat Dec 19.
Generated 17:15 EST. Winds kt, directions TRUE (magnetic = true + 7°). Sunset 17:18.

## Now
- **Wind (est.)** NNW 330° at **7 kt**, gust/peak est. **10 kt** — speed = mean of KCAE/KCUB/KAIK/KAGS obs (estimate); direction = KCAE METAR distance-weighted vector average.
- RC Winds Lexington County Airport: **unavailable this run**.
- **Wind chill 44 °F**
- Feels-like next 6 h: 18:00 40 °F (wind chill)
- Rwy 18: headwind -7, crosswind 3 R · Rwy 36: headwind 7, crosswind 3 L (sustained).
- Temp/dew **48/32 °F** (KCAE/KCUB obs; 6J0 sensor broken) · Altimeter 30.06 · **DA -250 ft** · KCAE sky FEW040

## Next 6 h

| Time | Wind | Gust | Rwy 36 HW / XW | Temp/Dew °F | DA ft | Mix ft AGL | Sky % | Ceiling | Decay chk |
|---|---|---|---|---|---|---|---|---|---|
| 17:00 (obs/est) | 330° 7 | 10 | 7 / 3 L (g 4 L) | 48/32 | -250 | 1310 | 1 | none | 5 |
| 18:00 | 345° 4 | 7 | 4 / 0 (g 1 L) | 42/38 | -640 | 590 | 1 | none | 3 |
| 19:00 | 357° 2 | 6 | 2 / 0 (g 1 R) | 38/38 | -910 | 420 | 1 | none | 2 |
| 20:00 | 349° 1 | 4 | 1 / 0 (g 0) | 36/36 | -1060 | 390 | 1 | none | 2 |
| 21:00 | 15° 0 | 4 | 0 / 0 (g 2 R) | 35/35 | -1130 | 420 | 1 | none | 2 |
| 22:00 | 39° 0 | 3 | 0 / 0 (g 3 R) | 34/34 | -1200 | 410 | 2 | none | 2 |
| 23:00 | 360° 0 | 3 | 0 / 0 (g 0) | 33/33 | -1280 | 410 | 1 | none |  |

**Outlook:** wind NNW–N 0–4 kt, peak gust ~7 kt around 18:00. Max 36 crosswind 0 kt sustained / 3 kt gust. DA up to -250 ft.

## Winds aloft (ft MSL) — speed kt, true dir, temp °C; **bold** = flagged
| ft MSL | 17:00 | 18:00 | 19:00 | 20:00 | 21:00 | 22:00 | 23:00 |
|---|---|---|---|---|---|---|---|
| 12000 | **41 kt 326° -6°C** (speed) | **41 kt 325° -5°C** (shear,speed) | **39 kt 321° -5°C** (shear,speed) | **36 kt 317° -4°C** (shear,speed) | 35 kt 311° -4°C | 34 kt 305° -4°C | 33 kt 300° -3°C |
| 10500 | **36 kt 326° -4°C** (speed) | **35 kt 326° -3°C** (speed) | **36 kt 322° -3°C** (speed) | 34 kt 320° -2°C | 33 kt 315° -2°C | 32 kt 310° -2°C | 30 kt 304° -1°C |
| 9000 | 31 kt 325° -2°C | 30 kt 327° -1°C | 31 kt 324° -0°C | 31 kt 324° -0°C | 31 kt 321° +0°C | 29 kt 318° +0°C | 27 kt 312° +1°C |
| 7500 | 28 kt 325° -1°C | 27 kt 328° -0°C | 27 kt 327° +1°C | 28 kt 329° +2°C | 28 kt 327° +2°C | 27 kt 327° +2°C | 24 kt 323° +3°C |
| 6000 | 24 kt 330° +1°C | 25 kt 332° +1°C | 26 kt 332° +2°C | 26 kt 333° +3°C | 26 kt 332° +3°C | 23 kt 333° +4°C | 22 kt 333° +4°C |
| 4500 | 20 kt 335° +1°C | 24 kt 336° +1°C | 25 kt 336° +2°C | 26 kt 335° +2°C | 24 kt 336° +3°C | 20 kt 337° +3°C | 19 kt 337° +4°C |
| 3000 | 14 kt 340° +1°C | 18 kt 337° +1°C | 20 kt 339° +2°C | 21 kt 340° +2°C | 19 kt 350° +2°C | 14 kt 001° +2°C | **12 kt 352° +3°C** (shear) |
| 1500 | 13 kt 343° +5°C | 15 kt 343° +4°C | 14 kt 349° +4°C | **13 kt 359° +5°C** (inversion) | **13 kt 022° +5°C** (inversion) | **13 kt 056° +5°C** (inversion) | **12 kt 068° +4°C** (inversion) |
| Surface 452' | 7 kt 330° G10 +9°C | 4 kt 345° G7 +6°C | 2 kt 357° G6 +3°C | 1 kt 349° G4 +2°C | 0 kt 015° G4 +2°C | 0 kt 039° G3 +1°C | 0 kt 360° G3 +1°C |
Flags: 17:00 12000 ft: speed; 18:00 12000 ft: shear,speed; 19:00 12000 ft: shear,speed; 20:00 12000 ft: shear,speed; 17:00 10500 ft: speed; 18:00 10500 ft: speed; 19:00 10500 ft: speed; 23:00 3000 ft: shear; 20:00 1500 ft: inversion; 21:00 1500 ft: inversion; 22:00 1500 ft: inversion; 23:00 1500 ft: inversion
Method: noaa_hrrr pressure-level profile at 6J0 (NOAA HRRR GRIB2 direct from NOAA, bilinear to 6J0), u/v/T linearly interpolated in height (geopotential, MSL); model only (CAE FB winds aloft retired 2026-11-03). Flags: arrow yellow ≥25 kt, red ≥35 kt; shear = vector difference ≥20 kt vs the level below, ≥35 kt vs the surface, or direction change ≥60° with both ≥10 kt; inversion = ≥2 °C warmer than the level/surface below; anomaly = layer lapse >3.5 °C/1000 ft between aloft levels or ≥20 °C from ISA.

## Method & sources
- Wind = ½ NWS gridpoint (6J0) + ½ mean of NBM/LAMP sustained wind at KCAE, KCUB, KAIK, KAGS. Gust = mean of NWS grid gust, the 4-station gust fit, and (17:00–21:00) 4.7+0.61·KCAE; ≥ wind+3. Decay column = sunset wind-decay model (sanity check only, ⚠ = differs >3 kt).
- Components (table and 6J0 Runway winds panel): true runway headings 171°/351° with true winds (≡ 178°/358° magnetic). XW R/L = wind from the right/left of the landing aircraft. DA uses forecast T/Td and current KCAE/KCUB altimeter 30.06 held constant (moist-air density: station pressure from the altimeter, Buck vapour pressure from Td; winds-aloft cells use the model level pressure and T/Td; surface cell = this DA).
- KCAE webcam (EarthCam live stream): FAILED: live lookup failed (IndexError('list index out of range')); still snapshot stale (Sat, 19 Dec 2026 13:27:17 GMT) [VM frame not used: VM frame stale (captured 08:30 EST, 525 min old)]
- FAA SEAMS stadium TFRs (NOTAM 0/0367): ok: 3 events within 90 nm; venues: FAA AIS Stadiums (live, cached 2026-12-19T20:45Z)
- WPC Day 1 national forecast chart: ok; details from map.php
- GOES-19 GLM FED+GeoColor (STAR CDN): ok: 20263532201 2400x2400 crop (910, 318, 1772, 866)
- METAR (aviationweather.gov): ok: KAGS, KAIK, KCAE, KCUB
- KCAE METAR today (hi/lo so far): ok: 17 reports since midnight
- TAF KCAE/KAGS: ok
- TAF KCAE cloud layers (json): ok
- NOAA HRRR pressure levels: ok: model noaa_hrrr cycle 2026-12-19T21:00Z f00-f09 (noaa-hrrr-bdp-pds.s3.amazonaws.com; 187 MB, 76.6 s, cache hits 5); a required hour failed once and was retried OK
- NWS gridpoint raw: ok: https://api.weather.gov/gridpoints/CAE/58,51 (updated 2026-12-19T18:21:19+00:00)
- GFS LAMP (NOMADS lavtxt): ok: 2026-12-19 2130Z cycle
- NBM NBH text (NOMADS): ok: 2026-12-19 21Z cycle
- RC Winds Lexington County Airport 5-min: FAILED: stale: latest row 2026-12-18 12:00 EST (1755 min old)
- KCAE NEXRAD L2 + GLM (radar_panel.py): KCAE KCAE20261219_220403_V06 0.5deg, GLM 46 files, 0 flashes, 83.2s
- AWC G-AIRMET Tango LLWS/TURB-LO: ok
- WeatherNext 3 PoP (6J0, derived from 1 h precip percentiles): ok: 5 hour bins from 6J0_wn_20261218_00Z_full.csv, 6J0_wn_20261218_12Z_full.csv, 6J0_wn_20261219_00Z_full.csv, 6J0_wn_20261219_12Z_full.csv

```
TAF KAGS 191727Z 1918/2018 35010KT P6SM FEW050 FEW250 
  FM200000 00000KT P6SM SKC 
  TEMPO 2007/2011 2SM BR 
  FM201600 22003KT P6SM SKC
TAF KCAE 191727Z 1918/2018 34007KT P6SM FEW050 FEW250 
  FM192300 VRB03KT P6SM SKC
```
