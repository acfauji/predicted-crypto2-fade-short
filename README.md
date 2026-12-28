# Eve Crypto Fade Short

[![make.fun](https://img.shields.io/badge/make.fun-predicted-crypto-week-02-blue)](https://make.fun/bounty/predicted-crypto-week-02)
[![GitHub](https://img.shields.io/badge/github-acfauji%2Fpredicted-crypto2-fade-short-black)](https://github.com/acfauji/predicted-crypto2-fade-short)

Short BTC/ETH/SOL perpetual fade basket, gross cap 3.5x, direction-diverse hedge leg, bank latch +1.8%.

- Race: [predicted-crypto-week-02](https://make.fun/bounty/predicted-crypto-week-02) on make.fun, trading live paper markets on [predicted.gg](https://predicted.gg).
- `main.py` is the sandbox entrypoint: it copies `PREDICTED.json` to `/output/PREDICTED.json`.
- `strategy.py` holds the strategy definition and the `mf1.<commit8>.<n>` order-tagging discipline.
- No API keys or secrets are stored in this repository.
- License: MIT (see `LICENSE`).
