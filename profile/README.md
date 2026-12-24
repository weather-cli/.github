# weather-cli

**Check the weather from your terminal.** Colour-coded, no API key, standard library only.

weather-cli is a small command-line weather tool for macOS, Linux and Windows, written in Python with no third-party dependencies. The data comes from [Open-Meteo](https://open-meteo.com), so there is nothing to sign up for.

## Try it

```bash
pipx install git+https://github.com/weather-cli/weather-cli.git
weather Manchester
```

No Git? Use `pipx install https://github.com/weather-cli/weather-cli/archive/refs/heads/main.zip` instead. The [README](https://github.com/weather-cli/weather-cli#readme) has setup steps for each system.

## A quick tour

```bash
weather                        # your location, 3-day forecast
weather Paris, Texas           # add a region when a name is ambiguous
weather London --hourly        # hour by hour, grouped by date
weather London -p              # forecast plus the past 3 days
weather London --air           # current air quality
weather best-time              # driest, warmest and least windy times to go out
weather feels                  # why it feels warmer or colder than the air temperature
weather save London --name home
weather @home                  # a saved location
weather config set privacy true
```

## What it does

- Daily and hourly forecasts, with sunrise and sunset times and an optional look back at the past 7 days
- A "Did you mean?" prompt when a place name is ambiguous or misspelled
- Watch mode that refreshes the forecast on a timer
- Saved locations and a small settings file
- Metric or imperial units, and colour that switches off when output is piped
- Privacy mode that hides place names in the output, for screenshots and screen sharing. It is not anonymity: the weather services still see your IP address and the coordinates

## Get involved

Bug reports and ideas are welcome in the [issue tracker](https://github.com/weather-cli/weather-cli/issues).

## Data and credits

- Weather and geocoding: [Open-Meteo](https://open-meteo.com) (CC BY 4.0)
- Air quality: [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api), using data from the Copernicus Atmosphere Monitoring Service (CAMS)
- IP-based location: [ipinfo.io](https://ipinfo.io)
