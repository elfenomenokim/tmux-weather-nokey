<div align="center">

<img src="https://raw.githubusercontent.com/elfenomenokim/tmux-weather-nokey/main/docs/logo.svg" width="96" height="96" alt="tmux-weather-nokey: sun and cloud for the weather in a status line">

# tmux-weather-nokey

[한국어](README.ko.md)

A tmux plugin that shows current weather and a clock face in your status line without an API key.

tmux 3.x · POSIX sh · no API key

[![tmux](https://img.shields.io/badge/tmux-3.x-lightgrey)](https://github.com/tmux/tmux)
[![license](https://img.shields.io/github/license/elfenomenokim/tmux-weather-nokey)](https://github.com/elfenomenokim/tmux-weather-nokey/blob/main/LICENSE)

[Install](#install) · [Quick start](#quick-start) · [Why](#why) · [Full recording](#full-recording)

</div>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elfenomenokim/tmux-weather-nokey/main/docs/demo/weather-status-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/elfenomenokim/tmux-weather-nokey/main/docs/demo/weather-status-light.png">
  <img alt="A tmux status line with the weather and clock pill" src="https://raw.githubusercontent.com/elfenomenokim/tmux-weather-nokey/main/docs/demo/weather-status-light.png">
</picture>
</p>

## Install

With [TPM](https://github.com/tmux-plugins/tpm), add these lines to `~/.tmux.conf` above TPM’s `run` line:

```tmux
set -g @plugin 'elfenomenokim/tmux-weather-nokey'
set -g @weather-location 'Seoul'
set -g status-right '#{weather_pill}'
```

Press `prefix` + `I` to install the plugin. Without TPM, clone this repository and add `run-shell /path/to/tmux-weather-nokey/weather.tmux`.

## Quick start

The sample below reads a seeded cache, so it uses no live weather service.

```console
$ WEATHER_CACHE_DIR=/tmp/weather-nokey-cache scripts/weather.sh full
☀️ 14°C 70%
$ WEATHER_CACHE_DIR=/tmp/weather-nokey-cache scripts/weather.sh icon
☀️
$ WEATHER_CACHE_DIR=/tmp/weather-nokey-cache scripts/weather.sh temp
14°C 70%
```

Add the plugin and `#{weather_pill}` to `~/.tmux.conf` as shown above to display the segment in tmux.

## Why

You can put weather in tmux with one line: `#(curl -s 'wttr.in/Seoul?format=1')`. That line sends a request each time the status line refreshes it, and whatever comes back is what you see, including an error message or nothing at all. This plugin keeps the one-line setup and handles the parts that go wrong.

| | `curl wttr.in` in the status line | tmux-weather-nokey |
|---|---|---|
| API key | none | none |
| Requests | on status refreshes | one per cache interval, 30 minutes by default |
| Service down | empty or an error message | last good value, then one retry per interval |
| Second source | no | Open-Meteo, with `jq` and a known location |
| Display | plain text | coloured pill, or separate icon, temperature and clock parts |

## Full recording

The recording shows the status line inside an isolated tmux session with a seeded weather cache.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elfenomenokim/tmux-weather-nokey/main/docs/demo/weather-dark.gif">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/elfenomenokim/tmux-weather-nokey/main/docs/demo/weather-light.gif">
  <img alt="The weather pill in a tmux status line" src="https://raw.githubusercontent.com/elfenomenokim/tmux-weather-nokey/main/docs/demo/weather-light.gif">
</picture>

## Status formats

Use `#{weather_pill}` for the coloured segment, or place `#{weather}`, `#{weather_icon}`, `#{weather_temp}` and `#{clock_icon}` separately in `status-right`. For example, `#{weather}` prints `☀️ 14°C 70%`.

Set `@weather-units` to `metric` or `imperial`. `@weather-location` accepts a city or `lat,lon`; wttr.in can infer a location when it is empty, but the Open-Meteo fallback needs coordinates or a city name.

## How it gets weather

The plugin requests wttr.in first and uses Open-Meteo if that response is empty or invalid. It caches only a recognized weather line. A cache hit runs no network request; if both sources fail, the last good cached value remains visible and the failure is cached for one interval, so a down service is not queried on every status refresh. With nothing cached yet, `n/a` is shown and cached the same way. The default cache interval is 1800 seconds.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elfenomenokim/tmux-weather-nokey/main/docs/diagrams/cache-flow.dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/elfenomenokim/tmux-weather-nokey/main/docs/diagrams/cache-flow.light.svg">
  <img alt="The tmux plugin reads fresh cache, requests weather services when needed and retains the last good value" src="https://raw.githubusercontent.com/elfenomenokim/tmux-weather-nokey/main/docs/diagrams/cache-flow.light.svg">
</picture>

The scripts use POSIX `sh` and `curl`. `jq` is optional and enables the Open-Meteo fallback. No account or API key is required.

## Options

| tmux option | Default | Purpose |
|---|---|---|
| `@weather-location` | empty | City or `lat,lon` |
| `@weather-units` | `metric` | `metric` or `imperial` |
| `@weather-interval` | `1800` | Cache time in seconds |
| `@weather-timeout` | `3` | Request timeout in seconds |
| `@weather-humidity` | `on` | Set `off` to hide humidity |
| `@weather-lang` | `en` | wttr.in language code |

Each option can also come from an environment variable or `~/.config/tmux-weather-nokey/config` (`key=value`, one per line). Environment variables take priority, then tmux options, config file and defaults.

## Limits

`curl` is required. The fallback requires `jq` and a location it can resolve. Weather values depend on the upstream services and can be stale while both are unavailable. Keep the interval at 600 seconds or longer to avoid overloading the free services.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the shell checks and the review process.

## License

MIT. See [LICENSE](LICENSE).
