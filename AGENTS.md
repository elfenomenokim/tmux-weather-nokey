# AGENTS.md — tmux-weather-nokey

Instructions for an AI agent asked to install or configure this plugin for a user.

## Set up for a user

Goal: the user's tmux status line shows the weather. No API key and no account are involved.

1. Check what is present.
   - `tmux -V` prints a version (3.x). If not: `brew install tmux` (macOS) or `sudo apt install tmux` (Debian/Ubuntu).
   - `command -v curl` prints a path. `command -v jq` is optional (it enables the Open-Meteo fallback); install it only if the user agrees.
   - `ls ~/.tmux/plugins/tpm` tells whether TPM is installed; `~/.tmux.conf` may or may not exist (create it if not).
2. Only the person can say this. Ask exactly: "상태줄에 어느 도시의 날씨를 보여 드릴까요? (도시 이름 또는 위도,경도) 섭씨와 화씨 중 어느 쪽이 좋으세요?" Do not guess a home location.
3. Install, then write the options. All `set -g @weather-*` and `status-right` lines go above the TPM `run` line (or above the plugin's `run-shell` line).
   - With TPM: add `set -g @plugin 'elfenomenokim/tmux-weather-nokey'` above `run '~/.tmux/plugins/tpm/tpm'`, then `~/.tmux/plugins/tpm/bin/install_plugins`.
   - Without TPM: `git clone https://github.com/elfenomenokim/tmux-weather-nokey ~/.tmux/plugins/tmux-weather-nokey` and append `run-shell ~/.tmux/plugins/tmux-weather-nokey/weather.tmux` to `~/.tmux.conf`.
   - Add `set -g @weather-location '<their answer>'` and `set -g @weather-units 'metric'` (or `imperial`).
   - Put `#{weather_pill}` into the existing `status-right` (or `#{weather}`, `#{weather_icon}`, `#{weather_temp}`, `#{clock_icon}` separately). Keep the user's other status content.
4. Apply: `tmux source-file ~/.tmux.conf` (if no tmux server runs, the next `tmux` start applies it).
5. Prove it: `WEATHER_LOCATION='<their answer>' ~/.tmux/plugins/tmux-weather-nokey/scripts/weather.sh full` prints one line such as `☀️ 14°C 70%`; `~/.tmux/plugins/tmux-weather-nokey/scripts/clock.sh` prints one clock-face emoji; `tmux show -gv status-right` contains `scripts/weather.sh`. Then tell the user to look at the bottom line of tmux.
6. If it fails, in this order:
   - `n/a`: both weather services failed and nothing is cached. Check `curl -s 'https://wttr.in/Seoul?format=3'` reaches the network, then retry with a city name or `lat,lon`.
   - `status-right` still shows `#{weather_pill}`: the plugin did not run; check that the `run-shell` or TPM line exists and `tmux source-file ~/.tmux.conf` printed no error. TPM: `prefix` + `I`.
   - The first draw shows a blank pill: the first fetch is in flight; it fills within seconds.
   - Wrong city: wttr.in guessed from an empty location; set `@weather-location` and `source-file` again.
   - Do not delete the cache to fix a stale value unless the user changed an option.

## Repository work

- TPM entry point: `weather.tmux`; weather and clock scripts: `scripts/`.
- Keep `scripts/weather.sh` POSIX `sh`; do not add an API key or a runtime dependency beyond `curl` (with optional `jq` for fallback parsing).
- The project has no configured test or lint command. For a manual local check, run `sh -n scripts/weather.sh` and `bash -n weather.tmux`.
- Use only synthetic weather and isolated tmux socket names in demos. Never inspect or change an existing user tmux server while recording.
- Keep cache writes atomic and reject malformed upstream replies before replacing the last good value.
- Do not shorten the documented minimum 600-second interval; both weather services are free and rate-limited.

## Do not

- Do not shorten `@weather-interval` below 600 seconds; both services are free and rate-limited.
- Do not delete the cache to "fix" a stale value unless the user changed an option.
- Do not add API keys; the plugin needs none.

## Code Review Rules

A change is a real defect when it:

- uses a shell feature that POSIX `sh` does not have, or adds a runtime dependency beyond `curl` and the optional `jq`.
- makes a cache write non-atomic, or replaces the last good value with a malformed upstream reply.
- lets `@weather-interval` run below 600 seconds, or adds an API key requirement.
- changes the source order (wttr.in first, Open-Meteo fallback) or the `n/a` result when both fail and nothing is cached.
- renames a placeholder or segment without updating the README, so the documented `status-right` value stops working.
- breaks `sh -n scripts/weather.sh` or `bash -n weather.tmux`.

Not defects: wording, formatting, comment style, requested extra tests, or a renamed helper.
