# 🗄️ Memory Vault Steroid

**Agent memory you can inspect, prune and export.**

Built for people running long agent projects across sessions: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Memory board** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Memory Vault Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Notes kept: Notes = 340, Keep percent = 55 → **187.00 notes**
- Memory size: Notes = 220, KB each = 1.8 → **396.00 KB**
- Recall hit rate: Hits = 76, Queries = 90 → **84.44 %**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/memory-vault-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Memory board board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Notes kept** (notes)
- **Memory size** (KB)
- **Recall hit rate** (%)
- **Stale share** (%)
- **Summary compression** (%)
- **Tags per note** (tags)
- **Review minutes** (minutes)
- **Decision log entries** (entries)
- **Duplicate notes** (notes)
- **Context loaded** (tokens)
- **Export chunks** (chunks)
- **Vault health** (%)

## Honest limits

- Store decisions, not secrets; review memory before sharing it.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
