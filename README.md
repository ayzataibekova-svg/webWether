from pathlib import Path

# Presentation

[View Project Presentation]([presentation/presentation.pdf](https://github.com/ayzataibekova-svg/webWether/blob/ec367662920a10d8fd3876a2e73a08e9916a6218/wether%20app.pdf))

## Screenshots

![оОо]([screenshots/homepage.png](https://github.com/ayzataibekova-svg/webWether/blob/831b2a2a6739431dba0912aa4007356098b4394c/Screenshot%202026-12-10%20165124.png))

![ОоО]([screenshots/forecast.png](https://github.com/ayzataibekova-svg/webWether/blob/47d62c5a4dd5e70e896099d303a1cabb6a2ac2db/Screenshot%202026-12-10%20165207.png))

### Figma Design
![Figma Design]([https://www.figma.com/design/rZqWm2Fq5u9HMNOuu5TMoc/Portfolio-UI---Web---Mobile--Community-?node-id=0-1&t=KlwGr2auAxdjQ2Ic-1](https://www.figma.com/design/rZqWm2Fq5u9HMNOuu5TMoc/Portfolio-UI---Web---Mobile--Community-?node-id=0-1\&t=KlwGr2auAxdjQ2Ic-1))



readme = r"""# Weather Forecast

A simple, responsive weather forecast website built with **HTML, CSS, and JavaScript**. Users can search for a city, view its current weather and a five-day forecast, save favorite cities, and get basic clothing and umbrella advice.

## Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Technologies](#technologies)
- [APIs Used](#apis-used)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Run Locally](#run-locally)
- [Deployment](#deployment)
- [How It Works](#how-it-works)
- [Error Handling](#error-handling)
- [API Keys](#api-keys)
- [Credits](#credits)

## About the Project

Weather Forecast helps users quickly check weather conditions in cities around the world. The website has a simple interface and displays information such as temperature, weather conditions, wind speed, humidity, timezone, and a forecast for the next five days.

The page automatically loads the weather for **Bishkek** when it starts. Users can search for another city using the search field.

## Features

- **City search:** Find a city by entering its name. Press the Search button or Enter.
- **Current weather:** View temperature, weather description, wind speed, humidity, timezone, and the page's update time.
- **Five-day forecast:** View the weather description and minimum/maximum temperature for up to five days.
- **Weather icons:** Display an emoji based on the weather code returned by the weather service.
- **Favorite cities:** Save or remove the currently displayed city using the checkbox. Saved cities appear as buttons and can be opened again.
- **Saved favorites:** Favorite city names are stored in the browser's `localStorage`, so they remain available in that browser after the page is reopened.
- **City photo:** The website tries to load a photo of the searched city from the Russian Wikipedia REST API and uses the English Wikipedia API as a fallback.
- **Clothing advice:** Get a basic clothing suggestion based on the current temperature and wind speed.
- **Umbrella advice:** Get a reminder when the weather code indicates rain, or a suggestion to use a hood when it indicates snow.
- **Responsive layout:** The layout adapts to smaller screens.
- **Loading and error messages:** A loading message is displayed while data is being requested, and an error is shown if the city cannot be found or a request fails.

## Technologies

| Technology | Purpose |
|---|---|
| HTML5 | Defines the page structure and content. |
| CSS3 | Styles the interface, cards, colors, layout, and responsive design. |
| JavaScript (ES6+) | Handles search, API requests, rendering, favorites, and advice. |
| Fetch API | Sends HTTP requests to the external APIs. |
| `localStorage` | Saves favorite city names in the browser. |
| GitHub Pages | Hosts the static website online. |
| GitHub Actions | Automatically deploys the project to GitHub Pages. |

No frontend framework, package manager, or build tool is required.

## APIs Used

### 1. Open-Meteo Geocoding API

The geocoding API converts the city name entered by the user into geographic coordinates (latitude and longitude).

Example endpoint:

```text
https://geocoding-api.open-meteo.com/v1/search?name=Bishkek&count=1&language=ru&format=json
```

The project uses the first matching result to obtain the city's name, country, latitude, and longitude.

### 2. Open-Meteo Forecast API

The forecast API receives the coordinates and returns current weather and daily forecast data.

The project requests:

- Current temperature (`temperature_2m`)
- Relative humidity (`relative_humidity_2m`)
- Wind speed (`wind_speed_10m`)
- Current weather code (`weather_code`)
- Daily weather code (`weather_code`)
- Daily maximum temperature (`temperature_2m_max`)
- Daily minimum temperature (`temperature_2m_min`)
- Automatic timezone (`timezone=auto`)

Example endpoint structure:

```text
https://api.open-meteo.com/v1/forecast?latitude=LATITUDE&longitude=LONGITUDE&current=temperature_2m,relative_humidity_2m,wind_speed_10m,weather_code&daily=weather_code,temperature_2m_max,temperature_2m_min&timezone=auto
```

`LATITUDE` and `LONGITUDE` are replaced with the coordinates returned by the geocoding API.

Official website: https://open-meteo.com/

### 3. Wikipedia REST API

The project also tries to display a city photo. It first requests a page summary from Russian Wikipedia. If that request is unsuccessful, it tries English Wikipedia.

Example:

```text
https://ru.wikipedia.org/api/rest_v1/page/summary/Bishkek
```

The image is taken from the response's `originalimage.source` field, or from `thumbnail.source` if the original image is unavailable.

## Installation

This is a static website. You do not need to install Node.js, npm, or additional packages.

1. Download or clone this repository.
2. If you downloaded a ZIP file, extract it.
3. Open the project folder.
4. Make sure `index.html`, `style.css`, and `script.js` are in the same main folder.

To clone the repository, use:

```bash
git clone YOUR_REPOSITORY_URL
```

Replace `YOUR_REPOSITORY_URL` with the URL of your GitHub repository.

## Run Locally

### Option 1: Open the HTML file

1. Open the project folder.
2. Double-click `index.html`.
3. The website opens in your browser.
4. Make sure you have an internet connection because weather and city-photo information comes from external APIs.

### Option 2: Use Visual Studio Code and Live Server

1. Open the project folder in Visual Studio Code.
2. Open the Extensions section.
3. Search for and install **Live Server**.
4. Open `index.html`.
5. Right-click inside the file and choose **Open with Live Server**.
6. The website opens in your browser.

## Deployment

The project is configured for **GitHub Pages** deployment through **GitHub Actions**.

The workflow file is:

```text
.github/workflows/static.yml
```

The workflow:

1. Starts when code is pushed to the `main` branch. It can also be started manually from the Actions tab.
2. Checks out the repository.
3. Configures GitHub Pages.
4. Uploads the repository root as the website artifact.
5. Deploys the artifact to GitHub Pages.

### Enable GitHub Pages

1. Push the project to a GitHub repository.
2. Open the repository on GitHub.
3. Go to **Settings → Pages**.
4. Under the build and deployment settings, select **GitHub Actions** if it is not already selected.
5. Open the **Actions** tab and wait for the deployment workflow to finish successfully.
6. Open the website URL shown in the deployment details or in **Settings → Pages**.

After the workflow is configured, pushing new changes to `main` starts another deployment.

**Live website:** Add your published GitHub Pages URL here.

**GitHub repository:** Add your repository URL here.

## How It Works

1. When the page opens, JavaScript loads the saved favorites from `localStorage` and requests the weather for Bishkek.
2. When a user searches for a city, the browser sends a request to the Open-Meteo Geocoding API.
3. The application reads the city's coordinates from the geocoding response.
4. It sends a second request to the Open-Meteo Forecast API using those coordinates.
5. JavaScript updates the page with current weather information and the five-day forecast.
6. The application tries to load a city photo from Wikipedia.
7. The user can save the city to favorites. The favorite list is stored in `localStorage`.

### Main JavaScript functions

| Function | Purpose |
|---|---|
| `loadByCity(city)` | Finds the city and requests its weather data. |
| `renderCurrent(place, current, tz)` | Displays current weather information. |
| `renderForecast(daily)` | Creates forecast cards for up to five days. |
| `loadCityImage(cityName)` | Tries to load a city photo from Wikipedia. |
| `getAdvice(temp, code, wind)` | Creates clothing and umbrella advice. |
| `renderFavorites()` | Displays saved cities as clickable buttons. |
| `toggleLoading(value)` | Shows or hides the loading message. |
| `showError(message)` | Displays an error message. |
| `hideError()` | Clears and hides the error message. |

## Error Handling

The application displays an error when:

- The search field is empty.
- The city cannot be found.
- The geocoding request fails.
- The weather request fails.

If Wikipedia does not return a city image, the weather information can still be displayed; the photo section stays hidden.

## API Keys

The current project uses public API endpoints from Open-Meteo and Wikipedia and does not require an API key.

An internet connection is required for API requests. If an API is unavailable, the website may not be able to load new weather data or a city photo.

## Credits

- Weather and forecast data: [Open-Meteo](https://open-meteo.com/)
- City photos and page summaries: [Wikipedia REST API](https://www.mediawiki.org/wiki/API:REST_API)
- Hosting: [GitHub Pages](https://pages.github.com/)
- Deployment automation: [GitHub Actions](https://github.com/features/actions)

---

**Project:** Weather Forecast  
**Author:** Ayzat Aibekova  
**College:** Ala-Too  
"""

