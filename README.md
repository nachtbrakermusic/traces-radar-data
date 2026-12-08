# Traces Radar data library

Recorded days of real air traffic around airports, for Traces Radar, a MIDI plugin by NBMV Music
that plays a day of air traffic as notes and modulation. Each file is one airport over one day (UTC): every plane
within 40 nautical miles, airborne, as a track of positions, altitudes and speeds.

Flight data © ADSB.lol and its feeders (including FlyItalyADSB and TheAirTraffic.com), made available under the Open Database License 1.0. The full licence is in [LICENSE](LICENSE) (also at
https://opendatacommons.org/licenses/odbl/1-0/). If you use or share this data, keep this attribution and the
licence with it; a database made from it must be shared under the same licence. The flight data comes from
[ADSB.lol](https://adsb.lol), a community network of ADS-B receivers, through its open history archive
(https://github.com/adsblol/globe_history_2026).

46 airport-days: 23 airports on 2026-11-25 and 2026-11-29, 37.7 MB in all.

## Download

Every file is in the release **library-v1** of this repository:

    https://github.com/nachtbrakermusic/traces-radar-data/releases/download/library-v1/<file>

- `index.json` (also in this repository): every airport-day with its airport (ICAO code, name, city, country,
  position, time zone and UTC offset on that date), the date and weekday, planes, points, the coverage, the file's
  name, size and SHA-256.
- `<date>_<ICAO>.json.gz`: one airport-day, e.g. `2026-11-25_EGLL.json.gz`. (In `index.json` a file is named
  `2026-11-25/EGLL.json.gz`; a release file cannot sit in a folder, so the "/" becomes "_".)

Traces Radar downloads a day from here only when you ask for it, and checks it against its SHA-256 before it uses it.

## How the files are made

Cut from the ADSB.lol history archive with `tools/data/build_library.py` of the Traces Radar project: the planes
within 40 NM of the airport, airborne points only, at least 15 s apart per plane; each airport-day is scored for
coverage and kept at a score of 50 or more with at least 100 planes. The day files are gzip-compressed (RFC 1952).

## Day file format v1

    { "icao": "EGLL", "name": "Heathrow",
      "h":  [48 integers: planes seen per half hour, UTC],
      "pl": [ [callsign, aircraftType, [t, x, y, alt, gs,  t, x, y, alt, gs, ...]], ... ] }

- `t`: seconds since 00:00 UTC of the date.
- `x`, `y`: tenths of a unit on a 600 by 600 radar with the airport at 3000, 3000; 40 NM is 2800 from the centre;
  y grows southward.
- `alt`: hundreds of feet. `gs`: knots. Airborne points only; points at least 15 s apart per plane.
- A gap of more than 100 s between two points means the plane was out of range.

## Coverage

For each minute of the day (UTC), the planes in range: a plane is in range from one point to the next when they
are at most 100 s apart (as the plugin draws it), and in the minute of a point on its own.

    occupancy   share of the 1440 minutes with at least one plane in range
    meanInRange planes in range, averaged over the 1440 minutes; peakInRange the most in one minute
    emptyStretches  stretches of 10 minutes or more with no plane; longestEmpty in minutes
    continuity  how unbroken tracks are near the airport: of the time between consecutive points of a plane
    where both points lie within 30 NM, the share in gaps of at most 100 s (a longer gap there is
    a hole in the receivers' coverage, not a plane leaving the circle)
    score = 50 x occupancy + 30 x min(1, meanInRange / 8) + 20 x continuity, rounded, 0 to 100.

Made 2026-12-07. Built-in days of the plugin (Amsterdam, New York, Tokyo, Dubai on 25 November 2026) are not in the
library.

## The days

| City | Airport | ICAO | Date | Planes | Score | File |
|---|---|---|---|---|---|---|
| Anchorage | Ted Stevens Anchorage | PANC | 2026-11-25 | 625 | 99 | `2026-11-25_PANC.json.gz` |
| Anchorage | Ted Stevens Anchorage | PANC | 2026-11-29 | 422 | 98 | `2026-11-29_PANC.json.gz` |
| Atlanta | Hartsfield-Jackson Atlanta | KATL | 2026-11-25 | 1861 | 99 | `2026-11-25_KATL.json.gz` |
| Atlanta | Hartsfield-Jackson Atlanta | KATL | 2026-11-29 | 2053 | 99 | `2026-11-29_KATL.json.gz` |
| Copenhagen | Copenhagen Kastrup | EKCH | 2026-11-25 | 467 | 95 | `2026-11-25_EKCH.json.gz` |
| Copenhagen | Copenhagen Kastrup | EKCH | 2026-11-29 | 490 | 95 | `2026-11-29_EKCH.json.gz` |
| Frankfurt am Main | Frankfurt | EDDF | 2026-11-25 | 1449 | 98 | `2026-11-25_EDDF.json.gz` |
| Frankfurt am Main | Frankfurt | EDDF | 2026-11-29 | 1485 | 97 | `2026-11-29_EDDF.json.gz` |
| Hong Kong | Hong Kong International | VHHH | 2026-11-25 | 1499 | 98 | `2026-11-25_VHHH.json.gz` |
| Hong Kong | Hong Kong International | VHHH | 2026-11-29 | 1512 | 98 | `2026-11-29_VHHH.json.gz` |
| Innsbruck | Innsbruck | LOWI | 2026-11-25 | 670 | 89 | `2026-11-25_LOWI.json.gz` |
| Innsbruck | Innsbruck | LOWI | 2026-11-29 | 827 | 96 | `2026-11-29_LOWI.json.gz` |
| Istanbul | Istanbul | LTFM | 2026-11-25 | 868 | 96 | `2026-11-25_LTFM.json.gz` |
| Istanbul | Istanbul | LTFM | 2026-11-29 | 846 | 99 | `2026-11-29_LTFM.json.gz` |
| Johannesburg | Johannesburg O. R. Tambo | FAOR | 2026-11-25 | 245 | 85 | `2026-11-25_FAOR.json.gz` |
| Johannesburg | Johannesburg O. R. Tambo | FAOR | 2026-11-29 | 289 | 90 | `2026-11-29_FAOR.json.gz` |
| Las Vegas | Harry Reid Las Vegas | KLAS | 2026-11-25 | 1649 | 98 | `2026-11-25_KLAS.json.gz` |
| Las Vegas | Harry Reid Las Vegas | KLAS | 2026-11-29 | 1643 | 96 | `2026-11-29_KLAS.json.gz` |
| London | London Heathrow | EGLL | 2026-11-25 | 1966 | 99 | `2026-11-25_EGLL.json.gz` |
| London | London Heathrow | EGLL | 2026-11-29 | 2413 | 98 | `2026-11-29_EGLL.json.gz` |
| Los Angeles | Los Angeles International | KLAX | 2026-11-25 | 3230 | 99 | `2026-11-25_KLAX.json.gz` |
| Los Angeles | Los Angeles International | KLAX | 2026-11-29 | 2994 | 99 | `2026-11-29_KLAX.json.gz` |
| Louisville | Louisville Muhammad Ali | KSDF | 2026-11-25 | 1422 | 99 | `2026-11-25_KSDF.json.gz` |
| Louisville | Louisville Muhammad Ali | KSDF | 2026-11-29 | 1298 | 98 | `2026-11-29_KSDF.json.gz` |
| Madrid | Madrid Barajas | LEMD | 2026-11-25 | 873 | 98 | `2026-11-25_LEMD.json.gz` |
| Madrid | Madrid Barajas | LEMD | 2026-11-29 | 994 | 97 | `2026-11-29_LEMD.json.gz` |
| Memphis | Memphis International | KMEM | 2026-11-25 | 1347 | 99 | `2026-11-25_KMEM.json.gz` |
| Memphis | Memphis International | KMEM | 2026-11-29 | 1237 | 99 | `2026-11-29_KMEM.json.gz` |
| Mexico City | Mexico City International | MMMX | 2026-11-25 | 461 | 95 | `2026-11-25_MMMX.json.gz` |
| Mexico City | Mexico City International | MMMX | 2026-11-29 | 455 | 95 | `2026-11-29_MMMX.json.gz` |
| Paris | Paris Charles de Gaulle | LFPG | 2026-11-25 | 1533 | 98 | `2026-11-25_LFPG.json.gz` |
| Paris | Paris Charles de Gaulle | LFPG | 2026-11-29 | 1681 | 97 | `2026-11-29_LFPG.json.gz` |
| Reykjavík | Keflavík International | BIKF | 2026-11-25 | 137 | 58 | `2026-11-25_BIKF.json.gz` |
| Reykjavík | Keflavík International | BIKF | 2026-11-29 | 103 | 56 | `2026-11-29_BIKF.json.gz` |
| Seoul | Seoul Incheon | RKSI | 2026-11-25 | 761 | 100 | `2026-11-25_RKSI.json.gz` |
| Seoul | Seoul Incheon | RKSI | 2026-11-29 | 740 | 100 | `2026-11-29_RKSI.json.gz` |
| Singapore | Singapore Changi | WSSS | 2026-11-25 | 634 | 97 | `2026-11-25_WSSS.json.gz` |
| Singapore | Singapore Changi | WSSS | 2026-11-29 | 652 | 97 | `2026-11-29_WSSS.json.gz` |
| Sydney | Sydney Kingsford Smith | YSSY | 2026-11-25 | 558 | 92 | `2026-11-25_YSSY.json.gz` |
| Sydney | Sydney Kingsford Smith | YSSY | 2026-11-29 | 550 | 90 | `2026-11-29_YSSY.json.gz` |
| São Paulo | São Paulo Guarulhos | SBGR | 2026-11-25 | 749 | 98 | `2026-11-25_SBGR.json.gz` |
| São Paulo | São Paulo Guarulhos | SBGR | 2026-11-29 | 716 | 99 | `2026-11-29_SBGR.json.gz` |
| Toronto | Toronto Pearson | CYYZ | 2026-11-25 | 945 | 98 | `2026-11-25_CYYZ.json.gz` |
| Toronto | Toronto Pearson | CYYZ | 2026-11-29 | 885 | 98 | `2026-11-29_CYYZ.json.gz` |
| Zürich | Zürich | LSZH | 2026-11-25 | 1081 | 96 | `2026-11-25_LSZH.json.gz` |
| Zürich | Zürich | LSZH | 2026-11-29 | 1098 | 95 | `2026-11-29_LSZH.json.gz` |
