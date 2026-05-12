# WaveArt

[\![Play Now](https://img.shields.io/badge/▶%20Play%20Now-Live%20Demo-brightgreen?style=for-the-badge)](https://nebinbiju1.github.io/waveart/)

A polar function visualizer that draws beautiful mathematical curves around the unit circle — live in your browser.

\![WaveArt](https://raw.githubusercontent.com/nebinbiju1/waveart/main/preview.png)

## What it does

Type any function of `t` and watch it animate as a polar curve `r(t) = f(t)`. Layer multiple functions to build complex, overlapping patterns. Each curve gets its own colour and animates from 0 to 4π.

## Features

- **Live animation** — curves draw themselves progressively with a glowing tip
- **Multiple curves** — add as many functions as you want, each in a distinct neon colour
- **Example presets** — one-click examples including rose curves, cardioids, spirals, butterfly, and more
- **Remove curves** — delete individual curves from the active list
- **Light / dark mode** — toggle with the ☀ / ☾ button
- **Download** — saves a clean PNG of the canvas (no UI text)
- **Reset** — clears all curves and starts fresh

## Getting started

```bash
git clone https://github.com/nebinbiju1/waveart.git
cd waveart
python3 -m http.server 8080
```

Then open **http://localhost:8080** in your browser.

## Function syntax

The variable is `t` (or `theta`). Use `^` for exponentiation.

| Syntax | Meaning |
|--------|---------|
| `sin(3*t)` | Rose with 3 petals |
| `1 + cos(t)` | Cardioid |
| `1 + 2*cos(t)` | Limaçon |
| `sqrt(abs(cos(2*t)))` | Lemniscate |
| `exp(sin(t)) - 2*cos(4*t)` | Butterfly curve |
| `t / (4*PI)` | Archimedean spiral |

**Supported functions:** `sin` `cos` `tan` `asin` `acos` `atan` `abs` `sqrt` `cbrt` `pow` `exp` `log` `log2` `log10` `floor` `ceil` `round` `sign` `min` `max`

**Constants:** `PI` `E`

## Built with

Vanilla HTML, CSS, and Canvas API — no dependencies.
