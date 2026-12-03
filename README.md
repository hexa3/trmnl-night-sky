# Night Sky ✦ for TRMNL

a live star chart of the sky above u, drawn for e-ink, plus a forecast that answers one question: *is tonight worth going outside?*

**[writeup](https://sheheryar.xyz/night-sky/)** · [TRMNL](https://usetrmnl.com/) · [plugin source](plugin/src/) · [all my projects](https://sheheryar.xyz/projects)

<img src="docs/full.png" width="800" alt="Full layout: a round all-sky star chart with constellation lines and the Moon on the left, and tonight's score, timeline, planets and highlights on the right">

*the full layout. this is the actual 1-bit output, so its exactly what the e-ink panel shows*

## What is it?

[TRMNL](https://usetrmnl.com/) is an e-ink screen that sits on ur desk and shows plugins. this one is a plugin that shows the night sky.

every refresh, the backend works out where ~2,300 stars, 89 constellation figures, the Milky Way, all seven planets and the Moon are above **ur** location right now. it projects them onto a dome chart and sends them to the TRMNL as compact vector paths. the panel beside the chart scores the night from 0 to 10 using real darkness hours, moonlight and the cloud forecast, then tells u when it gets dark, what the Moon is doing, which planets to look for and when, and whether a meteor shower or a close conjunction is on.

no API keys. no paid services. the astronomy engine is written from scratch in pure Python and checked against [PyEphem](https://rhodesmill.org/pyephem/) to within 0.1°.

| half horizontal | half vertical | quadrant |
|---|---|---|
| <img src="docs/half_horizontal.png" alt="Half horizontal layout: the chart and a short forecast side by side"> | <img src="docs/half_vertical.png" alt="Half vertical layout: the chart above the forecast"> | <img src="docs/quadrant.png" alt="Quadrant layout: just the chart and the score"> |

*all 4 TRMNL layouts. they share one chart partial*

## Features

- **a real sky chart**: a [stereographic](https://en.wikipedia.org/wiki/Stereographic_projection) all-sky projection with the zenith in the middle and north up. east is on the left, the way the sky looks when u lie on ur back. stars down to magnitude 5 in six sizes, constellation stick figures, a dotted ecliptic, and altitude rings at 30° and 60°
- **a dithered Milky Way**: two brightness levels drawn with hand-built 1-bit dot patterns, so it looks like a glow on e-ink instead of a grey smudge
- **planets and the Moon** at their true positions. the Moon is drawn at its *actual phase*, and flipped for the southern hemisphere
- **labels that dont overlap**: placed greedily (Moon, then planets, then bright stars, then constellations), never spilling past the horizon. each one can sit right, left, above or below its object
- **a stargazing score, 0 to 10**: weighs astronomical darkness hours, Moon altitude x illumination through the night, and [Open-Meteo](https://open-meteo.com/) cloud cover for the dark window
- **tonights timeline**: sunset, astronomical dusk and dawn, sunrise, moonrise and moonset, and the longest *Moon-free dark window*
- **planet planner**: for each planet, its magnitude, rise time, and the best time and direction to look
- **highlights**: Moon–planet and planet–planet conjunctions (only when u can actually see them), active meteor showers with peak countdowns, and the next full and new moons
- **daytime aware**: during the day the chart shows *tonights* sky, an hour after civil dusk, so the screen is always useful
- **works anywhere on Earth**: southern hemisphere, polar night and midnight sun are all handled and tested (the score drops to 0 and darkness falls back to −12° when the sky never gets fully dark)
- **pixel perfect on e-ink**: `crispEdges`, `non-scaling-stroke` star dots and TRMNLs own pixel fonts. nothing relies on grey anti-aliasing

## How it works

```
 TRMNL cloud  ── polls every 30 min ──▶  Night Sky backend  (/sky?loc=lat,lon)
      │                                     │  astro.py   sun, moon, planets, precession, rise/set
      │                                     │  sky.py     projection, score, labels, highlights
      │                                     │  catalog    2,309 stars, 89 constellations, Milky Way
      │                                     └─ Open-Meteo cloud cover + timezone (optional, cached)
      ▼
 Liquid templates (plugin/src) turn ~20 KB of JSON into SVG + framework HTML ──▶ e-ink
```

the backend does the heavy lifting: about 2,300 coordinate transforms per request in roughly 20 ms. it sends geometry back as compact SVG path strings (`M412 133h0M…` for star dots, `M…L…` for figures), so the [Liquid](https://shopify.github.io/liquid/) stays simple and the payload stays around 20 to 25 KB.

| path | what it is |
|---|---|
| [`backend/server.py`](backend/server.py) | stdlib HTTP server (`GET /sky`, `/healthz`) |
| [`backend/sky.py`](backend/sky.py) | builds the payload |
| [`backend/astro.py`](backend/astro.py) | the dependency-free ephemeris |
| [`backend/data/catalog.json`](backend/data/catalog.json) | stars, constellations, Milky Way |
| [`plugin/`](plugin/) | a [trmnlp](https://github.com/usetrmnl/trmnlp) project, push it straight to TRMNL |
| [`tools/preview.py`](tools/preview.py) | local renderer: Liquid → Chromium screenshot → 1-bit PNG |
| [`tools/build_catalog.py`](tools/build_catalog.py) | builds the catalog |
| [`tests/test_sky.py`](tests/test_sky.py) | the tests |

## Accuracy

`astro.py` does:

- **Sun**: Astronomical Almanac low-precision formulae
- **Moon**: Schlyters method with 12 longitude and 5 latitude perturbation terms, plus topocentric parallax
- **planets**: JPL Keplerian elements (Standish) with IAU 1976 precession to the date
- **magnitudes**: Explanatory Supplement formulae, including Saturns ring tilt

checked against PyEphem over several dates and both hemispheres:

| body | worst error |
|---|---|
| Sun | 0.006° |
| Moon | 0.024° |
| planets | ≤ 0.08° |
| Moon illumination | 0.2 % |

one pixel on the full layout chart is about 0.3° of sky, so the errors are smaller than what the screen can even show.

## Running it

**backend**: needs Python 3.9+ and nothing else.

```sh
python3 backend/server.py                      # http://localhost:8080
curl "localhost:8080/sky?loc=51.48,0&label=Greenwich"
```

or with [Docker](https://www.docker.com/):

```sh
docker build -t night-sky . && docker run -p 8080:8080 night-sky
```

deploy it anywhere that serves HTTPS: [Render](https://render.com/), [Fly.io](https://fly.io/), [Railway](https://railway.com/), a VPS or a Raspberry Pi behind [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/).

| query param | what it means |
|---|---|
| `loc` | `lat,lon` (required). the TRMNL `lat_lon` field passes this straight through |
| `label` | place name for the title bar |
| `tz` | IANA zone. figured out from the coordinates through Open-Meteo if u leave it out |
| `mode` | `auto` (default, shows tonights sky in the daytime) or `now` |
| `clock` | `24` or `12` |
| `clouds` | `yes` or `no`. include the cloud forecast in the score |
| `t` | ISO instant to render, like `2026-12-14T22:00:00Z`. handy for the Geminids |

**plugin**:

1. set `polling_url` in [`plugin/src/settings.yml`](plugin/src/settings.yml) to ur backend
2. run `cd plugin && trmnlp login && trmnlp push`, or paste each `.liquid` file into a Private Plugins markup editor (Shared, Full, Half Horizontal, Half Vertical and Quadrant tabs) and copy the polling URL and form fields across
3. pick ur location in the plugin settings

**preview without a device**:

```sh
pip install python-liquid playwright pillow && playwright install chromium
python3 tools/preview.py --loc 31.52,74.36 --label Lahore
open preview/index.html            # grayscale + 1-bit renders of all four layouts
```

**tests**: `python3 -m unittest discover tests`. install `ephem` too to run the PyEphem cross-check.

## Acknowledgments

- star, constellation and Milky Way data: [d3-celestial](https://github.com/ofrohn/d3-celestial) by Olaf Frohn, BSD-3-Clause
- cloud forecast and timezone lookup: [Open-Meteo](https://open-meteo.com/) (free, no key)
- meteor shower calendar: [International Meteor Organization](https://www.imo.net/)
- planet elements: E. M. Standish, [JPL Solar System Dynamics](https://ssd.jpl.nasa.gov/)

## Contact

if u have any questions (or a clear sky) [email me](mailto:hello@sheheryar.xyz) :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/trmnl-night-sky)
