# Weather

A small weather page. Type the name of a city and see its current weather. No account or API key is needed.

**Live demo:** [mehmet-esat.github.io/WEATHER](https://mehmet-esat.github.io/WEATHER/)

## Features

- Current weather for cities around the world
- City names are turned into coordinates automatically
- Icons that match the weather code
- A layout for phones, tablets and desktops

## Run

Open `index.html` in a browser. There is nothing to install or build.

## How it works

1. The city name is sent to the geocoding service of Open-Meteo, which returns coordinates.
2. The coordinates are used to request the current weather.
3. The weather code in the answer selects the icon.

## Files

| File | Content |
| --- | --- |
| `index.html` | Page, search and requests |
| `style.css` | Styles |
| `script.js` | Icon table |

## Data and images

Weather data comes from [Open-Meteo](https://open-meteo.com/). Icons are loaded from Flaticon and Icons8, and the font from Google Fonts. An internet connection is required.

## Built with

HTML, CSS and JavaScript, without libraries.
