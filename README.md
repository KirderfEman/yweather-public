# [YWeather](https://yweather.vercel.app)

**Weather · Pollen · Air quality — one careful view of the hours ahead.**

YWeather is a responsive web application for deciding when it is a good hour
to be outside. It compares four major numerical weather models, adds a short
precipitation nowcast, shows Copernicus/CAMS pollen and air-quality information,
and turns the result into a transparent, personal **Your Weather Index** from
0 to 100.

It is used directly in the browser: public users do not need to clone the
repository, install dependencies, configure a database, create an account, or
run a local server. The application is built with **TypeScript**, **React 19**,
**TanStack Start**, **Vite**, **Tailwind CSS**, **TanStack Query**, **zustand**,
**recharts**, and **Leaflet**. Preferences live in the browser and weather data
comes from free public APIs.

> **Publication boundary:** this repository contains public documentation only.
> YWeather's source code, assets, development history, and operational files remain private during work in progress phase.


## Contents

- [What YWeather is good for](#what-yweather-is-good-for)
- [What the application contains](#what-the-application-contains)
- [How Your Weather Index works](#how-your-weather-index-works)
- [Data connections](#data-connections)
- [Third-party data and service terms](#third-party-data-and-service-terms)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [How to use the web application](#how-to-use-the-web-application)
- [Privacy and data handling](#privacy-and-data-handling)
- [Data boundaries](#data-boundaries)

## What YWeather is good for

- Planning walks, runs, cycling, commuting, gardening, and outdoor work.
- Comparing how strongly ECMWF, GFS, ICON, and GEM agree before trusting an hour.
- Seeing practical weather comfort rather than a long table of raw forecast values.
- Tracking personal pollen burden by species instead of using one generic pollen score.
- Checking rain timing, wind gusts, UV, pressure changes, air quality, smoke, dust,
  and storm potential in one place.
- Learning what measurements such as wet-bulb temperature, vapour-pressure deficit,
  CAPE, dew point, PM2.5, and AQI actually mean.

YWeather is a planning and explanation tool. It is not a medical device, an allergy
diagnosis, or medical advice.

## What the application contains

### Hero weather lens

The first screen is a living atmospheric scene rather than a static weather card.
It renders sun and moon position, stars, cloud, fog, rain, snow, wind-driven
particles, dust, smoke, and storm conditions from the selected hour. The hero shows:

- current or selected-hour temperature and weather condition;
- feels-like temperature and daily high/low;
- short narrative guidance for the hour;
- upcoming rain, strong gusts, pollen rises, dirty air, smoke, and storm-pollen risk;
- a miniature radar map opening into a larger live weather map;
- the current **Your Weather Index** with an expandable score receipt.

### Four-hour precipitation nowcast

The forecast request includes 15-minute precipitation and weather-code slots. For
the near term, YWeather summarizes whether precipitation is active, when it starts
or stops, the approximate clock times, precipitation type, intensity bands, and
the next four hours as an inspectable timeline.

### Day Walk

A horizontally scrollable, arcade-like hour-by-hour forecast journey. The animated
walker changes clothing, posture, pace, and accessories with cold, heat, wind,
rain, snow, storms, night, and high pollen. Hours can be clicked directly, dragged,
scrolled, or played as an automatic hour-by-hour tour.

### Forecast journal

The detail studio is synchronized to the selected hour and includes:

- a 24-hour rail with temperature, precipitation probability, and elevated-pollen markers;
- an interactive timeline for Your Index, feels-like temperature, gusts, rain, UV,
  pressure, humidity, cloud, AQI, and pollen;
- 24-hour, 48-hour, and full-range timeline views;
- an eight-day outlook including yesterday for comparison;
- comfort vitals for precipitation, wind and gusts, UV, pressure, humidity,
  dew point, wet-bulb temperature, airway load/VPD, and storm lift/CAPE;
- air-quality tiles for AQI, PM2.5, PM10, ozone, nitrogen dioxide, mineral dust,
  wildfire smoke, and sulphur dioxide;
- tap-to-explain panels written in plain language.

### Pollen and allergy studio

Inside the European CAMS pollen grid, YWeather tracks six counted species:

- alder
- birch
- olive
- grass
- mugwort
- ragweed

Each species has a four-step personal sensitivity control: **Muted**, **A little**,
**Moderate**, or **A lot**. The chosen level changes how strongly that species
affects Your Weather Index. Species cards also show current grains per cubic metre,
season state, related pollen families, possible oral-allergy cross-reactions, and a
year-so-far sparkline where archive data is available.

Plants that people commonly react to but CAMS does not count in this product —
for example hazel, cypress, ash, plane, oak, pine, nettle, plantain, and goosefoot —
are shown as seasonal and botanical context only. YWeather deliberately does not
invent measurements for them.

### Live weather map

A Leaflet map provides a radar thumbnail and a full-screen weather map with radar,
satellite/cloud frames, lightning strikes, playback controls, and the selected
location. Base and overlay tiles are loaded from public tile services with their
attribution preserved.

### Place and unit controls

- Search cities and towns through Open-Meteo geocoding.
- Use browser geolocation, reverse-geocoded through the app's server function.
- Return to up to five recent places.
- Switch between Celsius/metric and Fahrenheit/imperial display units.

## How Your Weather Index works

Your Weather Index is a transparent heuristic, not a black-box health score. The
four forecast voices are Europe's ECMWF IFS, NOAA's GFS, Germany's DWD ICON, and
Canada's GEM, all loaded through Open-Meteo model-specific variables.

For every hour:

1. Each of the four deterministic weather models receives its own 0–100 score.
2. Every model score starts at 100, representing an hour that asks nothing of you.
3. Points are deducted for measurable stressors:
   - cold or hot feels-like temperature;
   - precipitation amount and precipitation probability;
   - strong wind and gust exposure;
   - UV index above 3;
   - warm, very humid air;
   - dry-air airway load through vapour-pressure deficit and very low dew point;
   - pollen species the user has not muted, weighted by each sensitivity level;
   - air-quality index, using US AQI where available and European AQI otherwise.
4. The displayed index is the median of the available per-model scores.
5. The score receipt lists which categories caused the deductions.

The verbal bands are:

| Score | Meaning |
| ---: | --- |
| 86–100 | Clear |
| 72–85 | Easy |
| 58–71 | Soft |
| 44–57 | Mixed |
| 28–43 | Harsh |
| 0–27 | Stay in |

### Model agreement and uncertainty

Temperature uncertainty is shown as a range. When available, the range uses the
10th and 90th percentiles of the ICON ensemble; otherwise it falls back to the
spread of the deterministic models. A separate agreement measure compares the
four model temperatures: low agreement means the hour should be held loosely.

### Rain, storms, and pollen

Rain is treated by regime rather than as a simple benefit:

- sustained rain of at least 3 mm/h can wash pollen down and halves the pollen penalty;
- lighter rain or high precipitation probability gives only a small reduction;
- convective conditions do not earn relief because thunderstorm outflow can rupture
  pollen grains into smaller fragments;
- convective hours instead increase the pollen penalty slightly and can trigger the
  storm-shatter warning.

The convective test uses thunderstorm weather codes or CAPE/gust/precipitation
combinations. This is a conservative planning rule, not a prediction of individual
health effects.

## Data connections

No API keys or secrets are required.

| Service | Endpoint or integration | Used for | Called from |
| --- | --- | --- | --- |
| Open-Meteo Forecast API | `api.open-meteo.com/v1/forecast` | Four-model hourly/daily forecasts, current weather, yesterday, 15-minute precipitation slots | Browser |
| Open-Meteo Ensemble API | `ensemble-api.open-meteo.com/v1/ensemble` | ICON ensemble temperature members for uncertainty percentiles | Browser |
| Open-Meteo Air Quality API | `air-quality-api.open-meteo.com/v1/air-quality` | CAMS pollen, AQI, particulate matter, ozone, NO2, dust, smoke, SO2, UV archive/forecast | Browser |
| Open-Meteo Geocoding API | `geocoding-api.open-meteo.com/v1/search` | City and town search | Browser |
| OpenStreetMap Nominatim | `nominatim.openstreetmap.org/reverse` | Reverse-geocoding browser geolocation into a place name | Server function |
| LibreWXR | `api.librewxr.net` | Public radar/satellite tile frames and lightning GeoJSON | Browser |
| OpenStreetMap tiles | `tile.openstreetmap.org` | Standard base map tiles | Browser |
| Esri ArcGIS tiles | `server.arcgisonline.com` | Dark base map and labels for the radar thumbnail/modal | Browser |
| Google Fonts | `fonts.googleapis.com`, `fonts.gstatic.com` | Fraunces and Outfit typefaces | Browser |
| Vercel Analytics | `@vercel/analytics` | Deployment analytics when hosted with the current Vercel setup | Browser |

The hourly weather request covers temperature, apparent temperature, relative humidity,
dew point, wet-bulb temperature, vapour-pressure deficit, precipitation probability and
amount, weather code, wind speed/gusts/direction, cloud cover, UV index, surface pressure,
visibility, and CAPE. Daily rows add high/low temperature, precipitation probability and
sum, sunrise, sunset, UV maximum, maximum wind, and sunshine duration.

The Nominatim call is server-side because browsers cannot set the identifying
`User-Agent` expected by the service. The rest of the forecast and map data flow
is client-side after hydration.

## Architecture

YWeather is a small SSR-capable React application with a mostly client-side data
plane.

```text
Browser / home-screen installation
  └─ TanStack Start root route
      └─ lazy-loaded QuorumApp
          ├─ zustand persisted state hydration
          │   └─ place, recent places, unit, chart metric, pollen sensitivities
          ├─ TanStack Query
          │   ├─ loadAtmosphere()
          │   │   ├─ Open-Meteo forecast
          │   │   ├─ Open-Meteo ensemble
          │   │   └─ Open-Meteo air quality / CAMS pollen
          │   └─ loadPollenYear() when the CAMS pollen grid is present
          ├─ deriveHours()
          │   └─ median model weather, per-model scores, consensus index,
          │       agreement, pressure deltas, pollen burden, storm flags
          ├─ Lens
          │   ├─ particle atmosphere, hero, event list, score receipt
          │   ├─ nowcast timeline, weather map card, Day Walk
          └─ Journal
              ├─ hour rail, timeline chart, daily outlook
              ├─ comfort bento, air-quality diagnostics
              └─ species controls, year sparklines, explainers

TanStack Start / Nitro server
  └─ reversePlace() server function for Nominatim reverse geocoding
```

Important architectural properties:

- **No database:** there is nothing server-side to migrate or back up.
- **No authentication:** there are no accounts, sessions, or user profiles.
- **Local personalization:** zustand persists preferences to `localStorage` under
  the `quorum` key, currently schema version 2.
- **Resilient loading:** forecast, ensemble, and air-quality requests are started
  together; the forecast is required, while ensemble and air-quality failures degrade
  gracefully.
- **Pure scoring core:** atmospheric normalization and scoring live in framework-independent
  TypeScript functions, separate from the React rendering layer.
- **SSR shell, client data plane:** TanStack Start/Nitro serve the application and the
  reverse-geocoding function; live weather queries run from the browser after hydration.

## Technology stack

| Layer | Technology |
| --- | --- |
| Language | TypeScript, strict mode |
| UI | React 19, JSX/TSX |
| Application framework | TanStack Start, TanStack Router |
| Build system | Vite 8 |
| Server runtime/build output | Nitro, Vercel preset |
| Styling | Tailwind CSS 4 with custom theme tokens |
| Remote-state management | TanStack Query 5 |
| Browser state | zustand 5 with persistence |
| Charts | recharts |
| Maps | Leaflet |
| Icons | lucide-react |
| Hosting target | Vercel/Nitro serverless deployment |
| Analytics | Vercel Web Analytics |
| Browser metadata | Web manifest and application icons |

## How to use the web application

1. **Choose a place.** Use the place button to search for a city or town, or choose
   current location. Recent places remain available locally.
2. **Choose units.** Use the `°C`/`°F` control for metric or imperial display.
3. **Read the hero.** The large temperature, condition line, event list, and Your
   Weather Index summarize the selected hour.
4. **Open the score receipt.** Select the index card to see exactly which weather,
   pollen, and air-quality deductions produced the number.
5. **Scrub time.** Drag the timeline, use arrow keys on the chart, tap the hour rail,
   choose a day card, or click hours in Day Walk. Use Back to now to return.
6. **Inspect the near-term rain.** When available, the four-hour nowcast shows start
   and stop times plus intensity by 15-minute slot.
7. **Open the radar.** Use the radar thumbnail for the animated weather map.
8. **Tune pollen sensitivity.** In Allergens & Pollen, set each species to Muted,
   A little, Moderate, or A lot. Mute every species for a weather-and-air-only index.
9. **Tap any technical tile or species name.** The modal explains the measurement,
   why it matters, and whether it is scored or only displayed.

Everything runs as the live web application. Optionally saving a browser shortcut
only makes it easier to return; it is not a local software installation.

## Privacy and data handling

- Preferences are stored only in browser `localStorage`.
- There is no application-owned user database.
- Browser geolocation is requested only when the user explicitly chooses it.
- Coordinates are necessarily sent to the public weather, air-quality, geocoding,
  radar, and tile services listed above in order to retrieve local data.
- Reverse geocoding passes through the app's server function, but the app does not
  persist the result server-side.
- Vercel Analytics is included in the root document when deployed with the current
  configuration.

## Data boundaries

- CAMS pollen counts are available only where the European pollen grid provides them.
  Outside that grid, YWeather keeps weather and air quality active but leaves pollen
  blank rather than fabricating values.
- Pollen is a modelled atmospheric count, not a personal exposure measurement.
- Weather and air-quality values are forecasts/model output and can be wrong,
  especially during convection, wildfire smoke, dust transport, and rapidly changing
  local conditions.
- Some diagnostic tiles appear only when meaningful or available; missing values are
  shown as blank rather than interpolated into certainty.
- Pressure, dew point, wet-bulb temperature, CAPE, and similar diagnostics are explained
  for context. Only the documented index deductions affect Your Weather Index.
  
## Third-party data and service terms

YWeather is an independent interface. It is not endorsed by the weather, pollen,
map, or infrastructure providers listed here, and it does not grant any rights to
their material. Provider terms control and may change; review them before reuse,
redistribution, commercial use, or high-volume use.

Attribution and use notes:

- Weather data by [Open-Meteo.com](https://open-meteo.com/). Open-Meteo API data
  is offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with
  attribution requirements; the free API is non-commercial and rate-limited. See
  the [Open-Meteo license](https://open-meteo.com/en/license) and
  [terms](https://open-meteo.com/en/terms).
- Pollen and air-quality inputs include Copernicus Atmosphere Monitoring Service
  (CAMS) information. Copernicus requires clear and visible attribution. See the
  [CAMS licence](https://apps.ecmwf.int/datasets/licences/cams/).
- Radar and satellite layer data by [LibreWXR](https://librewxr.net/). The public
  API data is offered under CC BY 4.0, while particular upstream sources or regions
  may carry additional attribution or share-alike requirements.
- Map data and tiles: © OpenStreetMap contributors; see the
  [OpenStreetMap copyright page](https://www.openstreetmap.org/copyright). Dark
  basemap imagery is attributed as © Esri & OpenStreetMap.
- Fonts, hosting, analytics, and other services remain subject to their providers'
  own terms and licenses.

This notice is informational rather than legal advice.
