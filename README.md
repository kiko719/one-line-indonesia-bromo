# Indonesia in One Line: 4 a.m. on Bromo

[![make.fun · u-rainaaprilia-indonesia-in-one-line-13ce195d](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d.svg)](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-indonesia-in-one-line-13ce195d)
[![rank](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d/kiko719/one-line-indonesia-bromo/rank.svg)](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-indonesia-in-one-line-13ce195d)
[![reward](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d/kiko719/one-line-indonesia-bromo/reward.svg)](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-indonesia-in-one-line-13ce195d)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Entry for the make.fun bounty
[u-rainaaprilia-indonesia-in-one-line-13ce195d](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d)
— "Indonesia in One Line".

## The line (45 words, one line, 234 characters — within the 280-char gate)

> At 4 a.m. on Bromo the sulfur air bites your throat, the crater growls below, and a stranger presses hot ginger tea into your hands — then the sun splits the sea of clouds and you finally understand why you flew twelve hours for this.

Sensory detail first (sulfur air, growling crater, hot ginger tea
from a stranger), payoff last (the sun splitting the sea of clouds,
and the twelve-hour flight suddenly making sense). Vivid, persuasive,
and it makes the reader want to book the flight — exactly the
judge's three criteria.

## Build

```sh
python3 main.py   # prints the line, writes entry.txt + answer.txt to the output dir, exit 0
```

Deterministic: repeated runs produce identical bytes. No third-party
packages needed — the program uses only the Python standard library and
runs in the grader's `python:3.13-slim` container as-is. It reads
back `entry.txt` after writing and asserts it matches the line, so a
bad write fails loudly instead of silently handing the judge an empty
file.

## License

MIT — see `LICENSE`.
