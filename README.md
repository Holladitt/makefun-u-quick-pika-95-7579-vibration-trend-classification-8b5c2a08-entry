# Vibration Trend Classification and Onset Estimation

Entry for the make.fun bounty [Vibration Trend Classification and Onset Estimation](https://make.fun/bounty/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08) — a Python standard-library-only classifier that reads an irregularly sampled vibration series and reports its trend label plus the onset time of any change.

[![make.fun](https://make.fun/badge/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08.svg)](https://make.fun/bounty/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08)
[![rank](https://make.fun/badge/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08/Holladitt/makefun-u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08-entry/rank.svg)](https://make.fun/bounty/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08)
[![reward](https://make.fun/badge/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08/Holladitt/makefun-u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08-entry/reward.svg)](https://make.fun/bounty/u-quick-pika-95-7579-vibration-trend-classification-8b5c2a08)

## Entry

`main.py` (Python 3.13, standard library only) reads one JSON line from `MAKEFUN_INPUT_DIR/<id>.in` (`timestamps` + `values`) and writes `{"label": ..., "onset_time": ...}` to `MAKEFUN_OUTPUT_DIR/<id>.out`. Labels: `sustained_rise`, `step_stable`, `spike_recovery`, `no_change`, `insufficient_data` — with the brief's rules A/B/C for insufficient data, glitch and inactive-floor handling, and onset estimated within the bracketing active readings.

## Run

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=examples/input MAKEFUN_OUTPUT_DIR=out python3 main.py
```
