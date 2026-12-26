# Weather Pro

A responsive, single-page weather dashboard with live forecasts, air quality, location search, and an animated day/night sky. It works immediately in deterministic demo mode; add an OpenWeatherMap API key to switch to live weather data.

[![HTML](https://img.shields.io/badge/HTML-5-e34f26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML) [![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?style=flat-square&logo=javascript&logoColor=222)](https://developer.mozilla.org/en-US/docs/Web/JavaScript) [![License: MIT](https://img.shields.io/badge/License-MIT-3b82f6?style=flat-square)](LICENCE)

## Overview

Weather Pro is a no-build weather app built with vanilla HTML, CSS, and JavaScript. Its dashboard combines a prominent current-temperature display and forecast charts with an animated sky that responds to weather and time of day. No account or API key is needed to explore the app in demo mode.

## Features

- **Current conditions:** temperature, feels-like temperature, daily high/low, humidity, wind, and pressure.
- **Forecasts:** an 8-hour outlook and a 5-day forecast, with an interactive temperature chart.
- **Air and sunlight:** Air Quality Index, sunrise, and sunset information.
- **Flexible units:** switch between Celsius and Fahrenheit.
- **Find places:** search by city, use voice search where supported, or request weather for your current location.
- **Favorites and history:** save places, remove individual favorites, revisit recent searches, and share current conditions.
- **Quick refresh:** refresh the current city or location and see when it was last updated.
- **Animated sky:** day/night scenes, stars, clouds, rain, lightning, and occasional rainbows; includes a manual day/night override.
- **Personalization:** dark/light theme, contextual weather tips, and responsive layouts.
- **Demo or live data:** demo mode works without setup; configure an OpenWeatherMap key in the app to enable live conditions, forecasts, and air-quality data.

## Run locally

There are no build steps, package installs, or project dependencies. Use a local web server for the full browser experience:

```bash
git clone https://github.com/Sonu-H-N/weather-app.git
cd weather-app
python3 -m http.server 8000
```

Open <http://localhost:8000> in your browser. You can also open `index.html` directly to try demo mode, but browser features such as geolocation and service workers require `localhost` or HTTPS. Geolocation also requires your permission. Voice search availability depends on the browser.

## Enable live weather

1. Create a free API key through [OpenWeatherMap](https://openweathermap.org/api).
2. Open Weather Pro and select **Data source**.
3. Paste the key and save it. The app will use live weather data; remove the key from the same panel to return to demo mode.

The key is saved in your browser's `localStorage`, and requests are made directly from your browser to OpenWeatherMap. There is no backend proxy. Treat a key used in a public frontend as visible to visitors; do not put sensitive credentials in the app.

## Technology

| Technology | Use |
|---|---|
| HTML5, CSS3, vanilla JavaScript | App structure, styling, animations, and behavior |
| [OpenWeatherMap API](https://openweathermap.org/api) | Optional live weather, forecast, and air-quality data |
| [Chart.js](https://www.chartjs.org/) | Temperature chart |
| Browser APIs | Geolocation, Web Speech, local storage, sharing, and service workers |
| Google Fonts | Fraunces and Inter typography |

## Project files

```text
weather-app/
├── index.html      # App markup and layout
├── style.css       # Theme, responsive styles, and sky animations
├── script.js       # Demo/live data, search, rendering, and interactions
├── sw.js           # Service-worker app-shell caching
├── manifest.json   # PWA metadata
├── LICENCE         # MIT license
└── README.md
```

### PWA note

The project includes a web app manifest and service worker. Both currently reference `icon.png`, but that asset is not present in the repository. Add the icon at the project root before relying on installation or offline app-shell caching; serve the app from `localhost` or HTTPS.

## Data and privacy

Favorites, recent searches, units, theme preference, and an optional API key are stored in browser `localStorage`. Weather requests go from the browser directly to OpenWeatherMap when live mode is enabled. The project does not include a backend.

## License

Released under the [MIT License](LICENCE).
