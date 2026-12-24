# Weather Website

A static HTML, CSS and JavaScript demo for looking up current weather by city through OpenWeather. It displays temperature, humidity, wind and conditions, with a Celsius/Fahrenheit toggle and condition-based backgrounds.

## Local use

Open `index.html` locally or serve the folder on localhost. Enter your own restricted OpenWeather API key when prompted; it stays in memory for that page session. Never commit a key. Hosted builds intentionally disable lookup until a server-side API proxy is implemented. Revoke or rotate any previously exposed key.

The GitHub Pages workflow builds the static site; it does not provide a secret store or backend.
