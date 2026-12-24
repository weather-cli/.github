# weather-cli

**Check the weather from your terminal.** Colour-coded, no API key, standard library only.

weather-cli is a small command-line weather tool for macOS, Linux, and Windows, written in Python with no third-party dependencies. The data comes from [Open-Meteo](https://open-meteo.com), so there is nothing to sign up for.

## Try it

```bash
pipx install git+https://github.com/weather-cli/weather-cli.git
weather Manchester
```

Need per-system setup steps? See the [installation guide](https://github.com/weather-cli/weather-cli/blob/main/README.md).

## A quick tour

```bash
weather                        # your location, 3-day forecast
weather Manchester             # a specific city
weather Paris, Texas           # add a region when a name is ambiguous
weather London --hourly        # hour by hour, grouped by date
weather London -p              # include the past 3 days
weather London --watch         # refresh the forecast on a timer
```

## What it does

- Current conditions and daily forecasts (1 to 7 days), with sunrise and sunset times
- Hourly forecasts, grouped by date
- An optional look back at the past 7 days
- A "Did you mean?" prompt when a place name is ambiguous or misspelled
- Watch mode that refreshes the forecast on a timer
- Metric or imperial units, and colour that switches off when output is piped
- Works on macOS, Linux, and Windows, with no third-party dependencies

## Get involved

Bug reports and ideas are welcome in the [issue tracker](https://github.com/weather-cli/weather-cli/issues).

## Credits

- Weather and geocoding: [Open-Meteo](https://open-meteo.com) (CC BY 4.0)
- IP-based location: [ipinfo.io](https://ipinfo.io)
