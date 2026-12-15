# Weather App

A desktop app built with Python and PyQt5. Enter a city name and click **Get Weather** to see the temperature in °F, a weather emoji, and a short description from OpenWeatherMap.

## Requirements

- Python 3
- PyQt5
- requests

## Setup

1. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api).

3. Set the key as an environment variable:

   **Windows (PowerShell):**
   ```powershell
   setx OPENWEATHER_API_KEY "your_api_key_here"
   ```

   **macOS / Linux:**
   ```bash
   export OPENWEATHER_API_KEY="your_api_key_here"
   ```

## Run

```bash
python app.py
```
