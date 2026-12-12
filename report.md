# 6J0 Aviation Weather
*Experimental - Verify official sources*
Base time 12:00 EST Sat Dec 12.
Generated 12:09 EST. Winds kt, directions TRUE (magnetic = true + 7°). Sunset 17:15.

## Now
- **Wind (est.)** ESE 117° at **5 kt**, gust/peak est. **8 kt** — speed = mean of KCAE/KCUB/KAIK/KAGS obs (estimate); direction = KCAE/KCUB METAR distance-weighted vector average.
- RC Winds Lexington County Airport: **unavailable this run**.
- Feels-like next 6 h: no heat index/wind chill (wind chill only below 50 °F, heat index from 80 °F)
- Rwy 18: headwind 3, crosswind 4 L · Rwy 36: headwind -3, crosswind 4 R (sustained).
- Temp/dew **53/28 °F** (KCAE/KCUB obs; 6J0 sensor broken) · Altimeter 30.36 · **DA -300 ft** · KCAE sky SCT150 SCT220

## Next 6 h

| Time | Wind | Gust | Rwy 18 HW / XW | Temp/Dew °F | DA ft | Mix ft AGL | Sky % | Ceiling | Decay chk |
|---|---|---|---|---|---|---|---|---|---|
| 12:00 (obs/est) | 117° 5 | 8 | 3 / 4 L (g 7 L) | 53/28 | -300 | 2370 | 28 | none |  |
| 13:00 | 145° 6 | 10 | 5 / 2 L (g 4 L) | 56/33 | -50 | 3010 | 43 | none |  |
| 14:00 | 143° 6 | 10 | 5 / 3 L (g 4 L) | 57/34 | 20 | 3370 | 47 | none |  |
| 15:00 | 144° 6 | 9 | 5 / 3 L (g 4 L) | 58/36 | 90 | 3300 | 54 | 15,000 ft |  |
| 16:00 | 142° 5 | 9 | 4 / 2 L (g 4 L) | 57/36 | 20 | 2830 | 71 | 15,000 ft | 5 |
| 17:00 | 126° 4 | 7 | 3 / 3 L (g 5 L) | 55/38 | -100 | 970 | 82 | 13,000 ft | 3 |
| 18:00 | 111° 3 | 7 | 1 / 2 L (g 6 L) | 53/38 | -240 | 590 | 88 | 13,000 ft | 2 |

**Outlook:** wind SE–ESE 3–6 kt, peak gust ~10 kt around 13:00. Max 18 crosswind 3 kt sustained / 6 kt gust. DA up to 90 ft.

## Winds aloft (ft MSL) — speed kt, true dir, temp °C; **bold** = flagged
| ft MSL | 12:00 | 13:00 | 14:00 | 15:00 | 16:00 | 17:00 | 18:00 |
|---|---|---|---|---|---|---|---|
| 12000 | 26 kt 247° -2°C | 26 kt 244° -2°C | 27 kt 248° -2°C | 29 kt 254° -3°C | 29 kt 248° -3°C | 30 kt 250° -5°C | **45 kt 251° -4°C** (shear,speed) |
| 10500 | 20 kt 242° -0°C | 21 kt 240° -0°C | 23 kt 243° -0°C | 25 kt 249° -0°C | 28 kt 248° -1°C | 28 kt 251° -2°C | **41 kt 248° -1°C** (shear,speed) |
| 9000 | 14 kt 235° +1°C | 15 kt 232° +1°C | 17 kt 232° +1°C | 20 kt 237° +2°C | 24 kt 241° +1°C | 28 kt 248° +1°C | **38 kt 250° +1°C** (shear,speed) |
| 7500 | 8 kt 230° +3°C | 10 kt 223° +3°C | 12 kt 216° +3°C | 15 kt 221° +3°C | 19 kt 229° +3°C | 24 kt 238° +3°C | 29 kt 254° +3°C |
| 6000 | 6 kt 213° +4°C | 8 kt 207° +4°C | 10 kt 197° +4°C | 12 kt 202° +4°C | 15 kt 212° +5°C | 19 kt 223° +5°C | 19 kt 249° +6°C |
| 4500 | 10 kt 186° +5°C | 11 kt 184° +5°C | 12 kt 176° +5°C | 13 kt 179° +5°C | 14 kt 188° +6°C | 16 kt 198° +6°C | 14 kt 213° +8°C |
| 3000 | 12 kt 163° +7°C | 12 kt 159° +6°C | 13 kt 155° +6°C | 12 kt 154° +6°C | 12 kt 158° +6°C | 14 kt 166° +6°C | 15 kt 159° +8°C |
| 1500 | 9 kt 127° +7°C | 9 kt 129° +8°C | 9 kt 130° +9°C | 9 kt 128° +10°C | 9 kt 130° +10°C | 10 kt 132° +10°C | 17 kt 115° +10°C |
| Surface 452' | 5 kt 117° G8 +11°C | 6 kt 145° G10 +13°C | 6 kt 143° G10 +14°C | 6 kt 144° G9 +14°C | 5 kt 142° G9 +14°C | 4 kt 126° G7 +13°C | 3 kt 111° G7 +12°C |
Flags: 18:00 12000 ft: shear,speed; 18:00 10500 ft: shear,speed; 18:00 9000 ft: shear,speed
Method: noaa_hrrr pressure-level profile at 6J0 (NOAA HRRR GRIB2 direct from NOAA, bilinear to 6J0), u/v/T linearly interpolated in height (geopotential, MSL); model only (CAE FB winds aloft retired 2026-11-03). Flags: arrow yellow ≥25 kt, red ≥35 kt; shear = vector difference ≥20 kt vs the level below, ≥35 kt vs the surface, or direction change ≥60° with both ≥10 kt; inversion = ≥2 °C warmer than the level/surface below; anomaly = layer lapse >3.5 °C/1000 ft between aloft levels or ≥20 °C from ISA.

## Method & sources
- Wind = ½ NWS gridpoint (6J0) + ½ mean of NBM/LAMP sustained wind at KCAE, KCUB, KAIK, KAGS. Gust = mean of NWS grid gust, the 4-station gust fit, and (17:00–21:00) 4.7+0.61·KCAE; ≥ wind+3. Decay column = sunset wind-decay model (sanity check only, ⚠ = differs >3 kt).
- Components (table and 6J0 Runway winds panel): true runway headings 171°/351° with true winds (≡ 178°/358° magnetic). XW R/L = wind from the right/left of the landing aircraft. DA uses forecast T/Td and current KCAE/KCUB altimeter 30.36 held constant (moist-air density: station pressure from the altimeter, Buck vapour pressure from Td; winds-aloft cells use the model level pressure and T/Td; surface cell = this DA).
- KCAE webcam (EarthCam live stream): ok (VM): 1920x1080, captured 12:09 EST
- WPC Day 1 national forecast chart: ok; details from map.php
- GOES-19 GLM FED+GeoColor (STAR CDN): ok: 20263461651 2400x2400 crop (910, 318, 1772, 866)
- METAR (aviationweather.gov): ok: KAGS, KAIK, KCAE, KCUB
- KCAE METAR today (hi/lo so far): ok: 12 reports since midnight
- TAF KCAE/KAGS: ok
- TAF KCAE cloud layers (json): ok
- NOAA HRRR pressure levels: ok: model noaa_hrrr cycle 2026-12-12T15:00Z f01-f10 (noaa-hrrr-bdp-pds.s3.amazonaws.com; 38 MB, 2.3 s, cache hits 9)
- NWS gridpoint raw: ok: https://api.weather.gov/gridpoints/CAE/58,51 (updated 2026-12-12T06:30:56+00:00)
- GFS LAMP (NOMADS lavtxt): ok: 2026-12-12 1630Z cycle
- FAA SEAMS stadium TFRs (NOTAM 0/0367): ok: 4 events within 90 nm; venues: FAA AIS Stadiums (live, cached 2026-12-11T21:12Z)
- KCAE NEXRAD L2 + GLM (radar_panel.py): KCAE KCAE20261212_165747_V06 0.5deg, GLM 46 files, 0 flashes, 6.9s
- NBM NBH text (NOMADS): ok: 2026-12-12 16Z cycle
- RC Winds Lexington County Airport 5-min: FAILED: stale: latest row 2026-11-23 15:50 EST (27140 min old)
- AWC G-AIRMET Tango LLWS/TURB-LO: ok
- WeatherNext 3 PoP (6J0, derived from 1 h precip percentiles): ok: 8 hour bins from 6J0_wn_20261212_00Z_full.csv

```
TAF KAGS 121121Z 1212/1312 00000KT P6SM SKC 
  FM121600 16005KT P6SM SCT200 
  FM130100 10003KT P6SM OVC250
TAF KCAE 121121Z 1212/1312 VRB03KT P6SM SKC 
  FM121600 16005KT P6SM SCT200 
  FM130100 10003KT P6SM OVC250
```
