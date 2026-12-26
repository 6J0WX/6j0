# 6J0 Aviation Weather
*Experimental - Verify official sources*
Base time 16:00 EST Sat Dec 26.
Generated 16:15 EST. Winds kt, directions TRUE (magnetic = true + 7°). Sunset 17:22.

## Now
- **Wind (est.)** SW 225° at **5 kt**, gust/peak est. **8 kt** — speed = mean of KCAE/KCUB/KAIK/KAGS obs (estimate); direction = 3-station METAR vector average (KCAE/KCUB calm, variable or stale).
- RC Winds Lexington County Airport: **unavailable this run**.
- Feels-like next 6 h: no heat index/wind chill (wind chill only below 50 °F, heat index from 80 °F)
- Rwy 18: headwind 3, crosswind 4 R · Rwy 36: headwind -3, crosswind 4 L (sustained).
- Temp/dew **55/21 °F** (KCAE/KCUB obs; 6J0 sensor broken) · Altimeter 30.41 · **DA -200 ft** · KCAE sky FEW200 SCT250

## Next 6 h

| Time | Wind | Gust | Rwy 18 HW / XW | Temp/Dew °F | DA ft | Mix ft AGL | Sky % | Ceiling | Decay chk |
|---|---|---|---|---|---|---|---|---|---|
| 16:00 (obs/est) | 225° 5 | 8 | 3 / 4 R (g 6 R) | 55/21 | -200 | 2700 | 1 | none | 5 |
| 17:00 | 189° 3 | 6 | 3 / 1 R (g 2 R) | 49/25 | -600 | 790 | 1 | none | 3 |
| 18:00 | 170° 2 | 5 | 2 / 0 (g 0) | 45/27 | -870 | 490 | 1 | none | 2 |
| 19:00 | 153° 1 | 4 | 1 / 0 (g 1 L) | 41/31 | -1130 | 420 | 5 | none | 1 |
| 20:00 | 158° 0 | 4 | 0 / 0 (g 1 L) | 39/30 | -1270 | 410 | 16 | none | 1 |
| 21:00 | 144° 0 | 4 | 0 / 0 (g 2 L) | 37/30 | -1410 | 400 | 35 | none | 1 |
| 22:00 | 129° 0 | 3 | 0 / 0 (g 2 L) | 35/29 | -1550 | 390 | 61 | 25,000 ft | 1 |

**Outlook:** wind S–SE 0–3 kt, peak gust ~6 kt around 17:00. Max 18 crosswind 1 kt sustained / 2 kt gust. DA up to -200 ft.

## Winds aloft (ft MSL) — speed kt, true dir, temp °C; **bold** = flagged
| ft MSL | 16:00 | 17:00 | 18:00 | 19:00 | 20:00 | 21:00 | 22:00 |
|---|---|---|---|---|---|---|---|
| 12000 | 32 kt 255° +0°C | 31 kt 259° +0°C | 29 kt 254° +0°C | 28 kt 253° +0°C | 27 kt 253° +1°C | 27 kt 249° +1°C | 28 kt 243° +0°C |
| 10500 | 27 kt 252° +3°C | 27 kt 254° +3°C | 26 kt 250° +3°C | 25 kt 249° +3°C | 25 kt 251° +3°C | 24 kt 249° +3°C | 24 kt 241° +3°C |
| 9000 | 22 kt 245° +5°C | 22 kt 245° +5°C | 21 kt 241° +5°C | 21 kt 238° +5°C | 21 kt 240° +5°C | 21 kt 237° +5°C | 21 kt 232° +5°C |
| 7500 | 15 kt 241° +6°C | 16 kt 233° +6°C | 16 kt 229° +6°C | 17 kt 223° +7°C | 18 kt 220° +7°C | 19 kt 219° +7°C | 18 kt 218° +6°C |
| 6000 | 11 kt 254° +6°C | 10 kt 236° +6°C | 10 kt 229° +7°C | 11 kt 218° +7°C | 13 kt 205° +8°C | 14 kt 201° +8°C | 14 kt 199° +7°C |
| 4500 | 9 kt 265° +5°C | 8 kt 260° +6°C | 7 kt 263° +6°C | 5 kt 250° +7°C | 4 kt 201° +8°C | 7 kt 179° +8°C | 8 kt 178° +7°C |
| 3000 | 6 kt 227° +4°C | 5 kt 237° +5°C | 5 kt 263° +5°C | 4 kt 270° +6°C | 1 kt 172° +6°C | 3 kt 155° +7°C | 5 kt 173° +7°C |
| 1500 | 6 kt 216° +8°C | 6 kt 211° +8°C | 5 kt 220° +7°C | **5 kt 199° +7°C** (inversion) | **7 kt 163° +7°C** (inversion) | **8 kt 165° +7°C** (inversion) | **8 kt 181° +7°C** (inversion) |
| Surface 452' | 5 kt 225° G8 +13°C | 3 kt 189° G6 +9°C | 2 kt 170° G5 +7°C | 1 kt 153° G4 +5°C | 0 kt 158° G4 +4°C | 0 kt 144° G4 +3°C | 0 kt 129° G3 +2°C |
Flags: 19:00 1500 ft: inversion; 20:00 1500 ft: inversion; 21:00 1500 ft: inversion; 22:00 1500 ft: inversion
Method: noaa_hrrr pressure-level profile at 6J0 (NOAA HRRR GRIB2 direct from NOAA, bilinear to 6J0), u/v/T linearly interpolated in height (geopotential, MSL); model only (CAE FB winds aloft retired 2026-11-03). Flags: arrow yellow ≥25 kt, red ≥35 kt; shear = vector difference ≥20 kt vs the level below, ≥35 kt vs the surface, or direction change ≥60° with both ≥10 kt; inversion = ≥2 °C warmer than the level/surface below; anomaly = layer lapse >3.5 °C/1000 ft between aloft levels or ≥20 °C from ISA.

## Method & sources
- Wind = ½ NWS gridpoint (6J0) + ½ mean of NBM/LAMP sustained wind at KCAE, KCUB, KAIK, KAGS. Gust = mean of NWS grid gust, the 4-station gust fit, and (17:00–21:00) 4.7+0.61·KCAE; ≥ wind+3. Decay column = sunset wind-decay model (sanity check only, ⚠ = differs >3 kt).
- Components (table and 6J0 Runway winds panel): true runway headings 171°/351° with true winds (≡ 178°/358° magnetic). XW R/L = wind from the right/left of the landing aircraft. DA uses forecast T/Td and current KCAE/KCUB altimeter 30.41 held constant (moist-air density: station pressure from the altimeter, Buck vapour pressure from Td; winds-aloft cells use the model level pressure and T/Td; surface cell = this DA).
- WPC Day 1 national forecast chart: ok; valid-time details unavailable (map.php/image mismatch: image Last-Modified 15:52 EST Sat Dec 26 is older than map.php issued 16:01 EST Sat Dec 26)
- KCAE webcam (EarthCam live stream): FAILED: live lookup failed (IndexError('list index out of range')); still snapshot stale (Sat, 26 Dec 2026 13:27:12 GMT) [VM frame not used: VM frame stale (captured 08:30 EST, 465 min old)]
- GOES-19 GLM FED+GeoColor (STAR CDN): ok: 20263602101 2400x2400 crop (910, 318, 1772, 866)
- METAR (aviationweather.gov): ok: KAGS, KAIK, KCAE, KCUB; re-fetched (cache-key change): metars: newest obs 20:35Z -> refetch 00:12Z; still stale, kept the first response
- FAA SEAMS stadium TFRs (NOTAM 0/0367): ok: 2 events within 90 nm; venues: FAA AIS Stadiums (live, cached 2026-12-25T22:15Z)
- KCAE METAR today (hi/lo so far): ok: 16 reports since midnight
- TAF KCAE/KAGS: ok
- TAF KCAE cloud layers (json): ok
- NOAA HRRR pressure levels: ok: model noaa_hrrr cycle 2026-12-26T20:00Z f00-f09 (noaa-hrrr-bdp-pds.s3.amazonaws.com; 377 MB, 29.9 s, cache hits 0)
- NWS gridpoint raw: ok: https://api.weather.gov/gridpoints/CAE/58,51 (updated 2026-12-26T19:26:13+00:00)
- GFS LAMP (NOMADS lavtxt): ok: 2026-12-26 2030Z cycle
- NBM NBH text (NOMADS): ok: 2026-12-26 20Z cycle
- RC Winds Lexington County Airport 5-min: FAILED: no CSV at C:\Users\VirtualUser\GrokBotFiles\Bots\AviationWeather\code\input\rcwinds_lex.csv (run fetch_rcwinds.ps1 on the Windows machine)
- KCAE NEXRAD L2 + GLM (radar_panel.py): KCAE KCAE20261226_210459_V06 0.5deg, GLM 46 files, 0 flashes, 81.4s
- AWC G-AIRMET Tango LLWS/TURB-LO: ok
- WeatherNext 3 PoP (6J0, derived from 1 h precip percentiles): ok: 6 hour bins from 6J0_wn_20261225_00Z_full.csv, 6J0_wn_20261225_06Z_full.csv, 6J0_wn_20261225_09Z_full.csv, 6J0_wn_20261225_12Z_full.csv, 6J0_wn_20261225_15Z_full.csv, 6J0_wn_20261225_18Z_full.csv, 6J0_wn_20261226_00Z_full.csv, 6J0_wn_20261226_06Z_full.csv, 6J0_wn_20261226_09Z_full.csv, 6J0_wn_20261226_12Z_full.csv

```
TAF KAGS 261730Z 2618/2718 VRB03KT P6SM FEW250 
  FM262300 00000KT P6SM BKN250 
  FM270200 00000KT P6SM SCT045 BKN120 
  FM271300 07004KT 5SM BR VCSH BKN025 OVC100 
  FM271600 06005KT 3SM -RA BKN010 OVC050
TAF KCAE 261730Z 2618/2718 VRB03KT P6SM FEW250 
  FM262300 00000KT P6SM BKN250 
  FM270300 00000KT P6SM SCT045 BKN120 
  FM271400 07005KT 5SM BR VCSH BKN025 OVC100 
  FM271700 07006KT 3SM -RA BKN010 OVC050
```
