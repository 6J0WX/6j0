# 6J0 Aviation Weather
*Experimental - Verify official sources*
Base time 09:00 EST Sat Jan 2.
Generated 09:45 EST. Winds kt, directions TRUE (magnetic = true + 7°). Sunset 17:26.

## Now
- **Wind (est.)** WSW 250° at **2 kt**, gust/peak est. **6 kt** — speed = mean of KCAE/KCUB/KAIK/KAGS obs (estimate); direction = 1-station METAR vector average (KCAE/KCUB calm, variable or stale).
- RC Winds Lexington County Airport: **unavailable this run**.
- Feels-like next 6 h: 10:00 47 °F (wind chill)
- Rwy 18: headwind 0, crosswind 2 R · Rwy 36: headwind -0, crosswind 2 L (sustained).
- Temp/dew **46/36 °F** (KCAE/KCUB obs; 6J0 sensor broken) · Altimeter 30.11 · **DA -430 ft** · KCAE sky BKN095

## Next 6 h

| Time | Wind | Gust | Rwy 36 HW / XW | Temp/Dew °F | DA ft | Mix ft AGL | Sky % | Ceiling | Decay chk |
|---|---|---|---|---|---|---|---|---|---|
| 09:00 (obs/est) | 250° 2 | 6 | -0 / 2 L (g 6 L) | 46/36 | -430 | 460 | 56 | 9,500 ft |  |
| 10:00 | 259° 5 | 9 | -0 / 5 L (g 9 L) | 48/38 | -290 | 780 | 61 | 9,000 ft |  |
| 11:00 | 276° 6 | 10 | 2 / 6 L (g 10 L) | 53/40 | 60 | 1200 | 62 | 5,800 ft |  |
| 12:00 | 284° 6 | 10 | 2 / 5 L (g 9 L) | 56/41 | 260 | 1300 | 54 | 7,000 ft |  |
| 13:00 | 301° 6 | 10 | 4 / 5 L (g 8 L) | 59/42 | 460 | 1670 | 56 | 7,000 ft |  |
| 14:00 | 312° 5 | 10 | 4 / 3 L (g 6 L) | 59/43 | 470 | 2040 | 42 | none |  |
| 15:00 | 339° 5 | 9 | 5 / 1 L (g 2 L) | 60/43 | 530 | 2500 | 28 | none |  |

**Outlook:** wind W–NNW 5–6 kt, peak gust ~10 kt around 12:00. Max 36 crosswind 6 kt sustained / 10 kt gust. DA up to 530 ft.

## Winds aloft (ft MSL) — speed kt, true dir, temp °C; **bold** = flagged
| ft MSL | 09:00 | 10:00 | 11:00 | 12:00 | 13:00 | 14:00 | 15:00 |
|---|---|---|---|---|---|---|---|
| 12000 | 35 kt 311° -4°C | 32 kt 314° -4°C | 33 kt 315° -4°C | 32 kt 312° -4°C | 32 kt 307° -4°C | 33 kt 304° -4°C | 34 kt 308° -4°C |
| 10500 | 34 kt 308° -3°C | 33 kt 311° -3°C | 34 kt 313° -2°C | 33 kt 312° -3°C | 33 kt 305° -3°C | 32 kt 302° -2°C | 33 kt 305° -2°C |
| 9000 | 31 kt 302° -1°C | 32 kt 307° -1°C | 33 kt 310° -1°C | 33 kt 307° -1°C | 32 kt 302° -1°C | 30 kt 301° -1°C | 31 kt 304° -0°C |
| 7500 | 28 kt 296° +1°C | 29 kt 300° +1°C | 30 kt 304° +1°C | 32 kt 303° +1°C | 30 kt 300° +1°C | 27 kt 302° +1°C | 27 kt 305° +2°C |
| 6000 | 24 kt 295° +4°C | 25 kt 296° +4°C | 27 kt 300° +4°C | 28 kt 302° +4°C | 26 kt 303° +4°C | 21 kt 308° +4°C | 19 kt 312° +4°C |
| 4500 | 22 kt 296° +7°C | 23 kt 297° +7°C | 26 kt 300° +7°C | 25 kt 307° +7°C | 22 kt 309° +6°C | 16 kt 321° +6°C | 12 kt 337° +5°C |
| 3000 | 22 kt 293° +10°C | 24 kt 298° +10°C | 26 kt 299° +10°C | 23 kt 308° +10°C | 17 kt 315° +9°C | 12 kt 339° +9°C | 11 kt 004° +9°C |
| 1500 | **23 kt 287° +13°C** (inversion,shear) | **22 kt 288° +13°C** (inversion) | 19 kt 288° +12°C | 15 kt 295° +12°C | 12 kt 303° +12°C | 8 kt 322° +12°C | 7 kt 358° +13°C |
| Surface 452' | 2 kt 250° G6 +8°C | 5 kt 259° G9 +9°C | 6 kt 276° G10 +12°C | 6 kt 284° G10 +13°C | 6 kt 301° G10 +15°C | 5 kt 312° G10 +15°C | 5 kt 339° G9 +16°C |
Flags: 09:00 1500 ft: inversion,shear; 10:00 1500 ft: inversion
Method: noaa_hrrr pressure-level profile at 6J0 (NOAA HRRR GRIB2 direct from NOAA, bilinear to 6J0), u/v/T linearly interpolated in height (geopotential, MSL); model only (CAE FB winds aloft retired 2026-11-03). Flags: arrow yellow ≥25 kt, red ≥35 kt; shear = vector difference ≥20 kt vs the level below, ≥35 kt vs the surface, or direction change ≥60° with both ≥10 kt; inversion = ≥2 °C warmer than the level/surface below; anomaly = layer lapse >3.5 °C/1000 ft between aloft levels or ≥20 °C from ISA.

## Method & sources
- Wind = ½ NWS gridpoint (6J0) + ½ mean of NBM/LAMP sustained wind at KCAE, KCUB, KAIK, KAGS. Gust = mean of NWS grid gust, the 4-station gust fit, and (17:00–21:00) 4.7+0.61·KCAE; ≥ wind+3. Decay column = sunset wind-decay model (sanity check only, ⚠ = differs >3 kt).
- Components (table and 6J0 Runway winds panel): true runway headings 171°/351° with true winds (≡ 178°/358° magnetic). XW R/L = wind from the right/left of the landing aircraft. DA uses forecast T/Td and current KCAE/KCUB altimeter 30.11 held constant (moist-air density: station pressure from the altimeter, Buck vapour pressure from Td; winds-aloft cells use the model level pressure and T/Td; surface cell = this DA).
- KCAE webcam (EarthCam live stream): ok (VM): 1920x1080, captured 09:40 EST
- WPC Day 1 national forecast chart: ok; details from map.php
- GOES-19 GLM FED+GeoColor (STAR CDN): ok: 20270021431 2400x2400 crop (910, 318, 1772, 866)
- METAR (aviationweather.gov): ok: KAGS, KAIK, KCAE, KCUB
- KCAE METAR today (hi/lo so far): ok: 9 reports since midnight
- FAA SEAMS stadium TFRs (NOTAM 0/0367): ok: 1 events within 90 nm; venues: FAA AIS Stadiums (live, cached 2027-01-01T23:15Z)
- TAF KCAE/KAGS: ok
- TAF KCAE cloud layers (json): ok
- NOAA HRRR pressure levels: ok: model noaa_hrrr cycle 2027-01-02T13:00Z f00-f09 (noaa-hrrr-bdp-pds.s3.amazonaws.com; 38 MB, 7.2 s, cache hits 9)
- NWS gridpoint raw: ok: https://api.weather.gov/gridpoints/CAE/58,51 (updated 2027-01-02T10:56:25+00:00)
- GFS LAMP (NOMADS lavtxt): ok: 2027-01-02 1430Z cycle
- NBM NBH text (NOMADS): ok: 2027-01-02 13Z cycle
- RC Winds Lexington County Airport 5-min: FAILED: no CSV at C:\Users\VirtualUser\GrokBotFiles\Bots\AviationWeather\code\input\rcwinds_lex.csv (run fetch_rcwinds.ps1 on the Windows machine)
- KCAE NEXRAD L2 + GLM (radar_panel.py): KCAE KCAE20270102_143457_V06 0.5deg, GLM 46 files, 0 flashes, 68.9s
- AWC G-AIRMET Tango LLWS/TURB-LO: ok
- WeatherNext 3 PoP (6J0, derived from 1 h precip percentiles): ok: 8 hour bins from 6J0_wn_20270101_00Z_full.csv, 6J0_wn_20270101_06Z_full.csv, 6J0_wn_20270101_09Z_full.csv, 6J0_wn_20270101_12Z_full.csv, 6J0_wn_20270101_15Z_full.csv, 6J0_wn_20270101_18Z_full.csv, 6J0_wn_20270102_00Z_full.csv, 6J0_wn_20270102_06Z_full.csv

```
TAF KAGS 021130Z 0212/0312 00000KT P6SM OVC080 
  FM021600 VRB03KT P6SM SCT040 BKN060
TAF KCAE 021130Z 0212/0312 VRB03KT P6SM OVC080 
  FM021600 VRB05KT P6SM SCT040 BKN060 
  FM030600 06005KT P6SM FEW040
```
