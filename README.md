# GuideAid

GuideAid is a voice-first accessibility companion for route guidance, nearby public transport discovery, and sign-supported text output.

## Features

- Voice commands for navigation, transport search, and text conversion.
- OpenStreetMap-based route display with live location tracking.
- Nearby bus-stop and taxi-point search.
- Sign-supported word cards with a graceful fallback when sign image assets are unavailable.
- Responsive, keyboard-friendly interface with clear microphone and location error states.

## Run locally

Use a local web server because browsers restrict microphone and geolocation access from `file://` pages:

```powershell
python -m http.server 5500
```

Open `http://localhost:5500` in a supported browser and allow microphone and location access when prompted.

## External services

The app uses Leaflet, OpenStreetMap tiles and Nominatim geocoding, OSRM routing, and Overpass transport data. Internet access is required for maps, routes, and transport search.

## Project structure

```text
index.html   Application markup
style.css    Responsive visual design
script.js    Voice, map, routing, transport, and sign-output logic
signs/       Optional sign-language assets
```
