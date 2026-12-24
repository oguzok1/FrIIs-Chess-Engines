# FrII's Chess Engines

Additional chess engines for FrII's Chess.

## About

This repository provides additional chess engines
that can be installed through FrII's Chess.

Stockfish is distributed separately with the main application.

## Available Engines

| Engine | Version | Source |
|---|---|---|
| ReedC | 0.2 | This repository |
| Leela Chess Zero | Latest release | Official repository |
| Maia-3 | Model-dependent | Official repository |
| Patricia | Latest release | Official repository |

Availability depends on operating system and architecture.

## Engine Installation

FrII's Chess uses `manifest.json` to identify available engines,
their download sources, versions and file checksums.

Engines may require additional files, such as neural network weights.

## Repository Structure

- `manifest.json` — engine catalog
- `licenses/` — license texts
- `THIRD_PARTY_NOTICES.md` — third-party acknowledgements
- `LICENSE` — repository license

## Disclaimer

Each engine is distributed under its own license.
Please refer to the corresponding official project
for licensing terms and additional information.
