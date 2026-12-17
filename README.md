# Look Up

**Look Up** is a location-aware personal sky dashboard built as a static website for GitHub Pages.

It answers a simple question: **what is happening in the sky from here, right now?**

## Version 1 features

- English and French, with a remembered language choice
- Browser location permission with city-search fallback
- Location remembered on the current device
- 12-hour time by default with a remembered 24-hour option
- Current Moon phase with a graphical illuminated Moon
- Moon illumination, rise/set, next full Moon and next new Moon
- Sunrise, sunset, daylight length, civil twilight and astronomical darkness
- Up to 10 constellations that are genuinely well placed above the horizon
- Naked-eye planet visibility for Mercury, Venus, Mars, Jupiter and Saturn
- Current observing conditions with a simple semicircular Poor → Excellent gauge
- Daylight state without hiding nighttime information
- Current weather with both Celsius and Fahrenheit
- Next actually visible ISS pass, including direction, maximum altitude and approximate distance
- Current humans-in-space counter and ISS crew count when available
- Independent failure states so one unavailable service does not break the whole page

## Main data and calculation sources

- **Astronomy Engine** for Sun, Moon and planet calculations
- **Open-Meteo** for weather and city search
- **OpenStreetMap / Nominatim** for a city-level name when device location is used
- **CelesTrak** for current ISS orbital elements, with public fallback sources
- **satellite.js** for ISS orbit propagation, observer look angles and Earth-shadow calculations
- **Launch Library 2 / The Space Devs** for current human spaceflight counts and active ISS expedition data
- **NASA/GSFC Scientific Visualization Studio** "Moon Phase and Libration" images for the Moon picture (a drawn Moon is used as a fallback)
- **D3-Celestial** (pinned to version 0.7.35) constellation name and line data, used to judge whether constellation shapes are well placed above the horizon

## Yearly Moon images

NASA publishes a new set of hourly Moon images for each calendar year, usually in the autumn before. The sets are listed in `NASA_MOON_FRAMES` at the top of `app.js`. When next year's set appears on [svs.gsfc.nasa.gov](https://svs.gsfc.nasa.gov/) (search "Moon Phase and Libration"), add its north-up and south-up frame links there. Without an entry for the current year, Look Up draws the Moon itself instead.

## Privacy

Look Up has no account system or custom backend. The chosen location is saved in the browser's local storage. Coordinates are sent only to the public services needed for local weather and place naming.

## Planned version 2 ideas

- Light-pollution estimate (Bortle class, SQM, naked-eye star count)
- Meteor showers
- Solar and lunar eclipses
- Daytime observing information
- Solar facts
- Solar flare and sunspot monitoring
- Space weather and aurora conditions
- Other useful sky events

## Deployment

The project is designed for GitHub Pages. Put `index.html`, `style.css`, `app.js`, `favicon.svg`, `apple-touch-icon.png` and `og-image.png` in the repository root and enable Pages from the `main` branch.