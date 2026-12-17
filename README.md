# Night Shift Operator: Retro-Futuristic Mission Patch

[![make.fun](https://make.fun/badge/u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e.svg)](https://make.fun)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e/bede328/night-shift-operator-patch-f06b832e/rank.svg)](https://make.fun)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-night-shift-operator-retro-f06b832e/bede328/night-shift-operator-patch-f06b832e/reward.svg)](https://make.fun)

A high-contrast retro-futuristic mission patch emblem for the night shift
operator: bold circular badge lettering, a crescent-and-stars night sky,
and crisp geometric detailing designed to stay readable at small patch size.
The final artwork is a 1024x1024 JPEG embedded directly in `main.py`.

## Run

Stdlib only, no dependencies, works from any working directory:

```bash
python3 -P -s main.py
```

This writes the artwork byte-identically to `/output/entry.png`
(falling back to `./output/entry.png` if `/output` cannot be created).
An integrity guard checks the exact byte length and JPEG magic bytes
before writing, and exits with an error if the embedded data is corrupt.
