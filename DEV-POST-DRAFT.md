---
title: My 2026 Archive: a stocker, a daughter, and a year of shipping in public
published: false
tags: newyearchallenge, solana, webdev, showdev
---

*This is a submission for the [DEV New Year Challenge](https://dev.to/challenges/new-year-2026-12-30), Build Your 2026 Archive prompt.*

## What I Built

**Herlianto, 2026 in receipts**: a personal, explorable archive of my 2026.

I worked as a stocker from 2017 to 2023 and have freelanced since. This year, with my wife and our 4-year-old daughter Putri, and money tight enough that every tool has to be free, I shipped hackathon builds, submitted security research, finished all 24 TryHackMe Advent of Cyber rooms, watched a trading agent I built finish rank 5 (+68.82%) in AgentPit, and started mPut Center, our family clothing shop named after Putri.

Instead of a highlight reel, every moment in the archive carries a **proof line**: a repo, a profile, an advisory ID, a submitted application. If I cannot point at it, it does not go in.

## Demo

Live: https://cunong05.github.io/dev-newyear-2026-archive/

Filter by Build, Security, Trading, Community or Family, or search the year. Try searching "daughter".

## Repo

https://github.com/cunong05/dev-newyear-2026-archive

## How I Built It

- `archive.json` is the single source of truth: month, category, story, proof.
- One static `index.html` renders a warm timeline with filters, live search and per-category stats. No backend, no tracking, hosted free on GitHub Pages.
- **Best use of Solana:** the page fingerprints `archive.json` with SHA-256 in the browser and checks live Solana devnet (`getSlot` and `getLatestBlockhash` via `api.devnet.solana.com`). The fingerprint, `77a5bf20b30c03d30274278fabf0f2c3213b167b36870d9cb08686876c838d93`, is the exact value you would write into a Solana memo transaction to anchor this archive, so the year cannot be quietly rewritten later. Refresh the demo and watch the devnet slot move.

## What 2026 taught me

Proof beats promises. A live demo, a public repo and an honest "not yet" opened more doors this year than any pitch. In 2027 I want the same receipts, with a shop that pays for itself.

AI assistance was used to build this submission, as allowed by the challenge rules.
