# Herlianto — My 2026 Archive

Build Your 2026 Archive entry for the DEV New Year Challenge.

A personal, explorable archive of my 2026: hackathon builds, security research, a rank-5 trading agent, 24/24 Advent of Cyber rooms, and mPut Center, the family shop named after my daughter.

## Live demo
https://cunong05.github.io/dev-newyear-2026-archive/

## How it works
- `archive.json` is the single source of truth: every moment has a month, category, story and a proof line.
- `index.html` renders a warm timeline with category filters, live search and per-category stats. No backend, no tracking.
- **Solana category:** the page fingerprints `archive.json` with SHA-256 in the browser and checks live Solana devnet (`getSlot`, `getLatestBlockhash` via `api.devnet.solana.com`). The fingerprint is the exact value you would write into a Solana memo transaction to anchor the archive so it cannot be quietly rewritten.

## Run locally
```bash
python3 -m http.server 8000
# open http://localhost:8000
```
