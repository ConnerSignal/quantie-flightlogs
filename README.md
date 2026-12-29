# Quantie Flight Logs
TLDR; 
See the hosted flight logs LIVE here:
https://connersignal.github.io/quantie-flightlogs/

Flight records from **Quantie**, a Star Citizen co-pilot AI. Kevin flies; Quantie logs, classifies, and debriefs. Each flight is captured, reconstructed, and documented in an interactive HTML report.

> **The project behind the logs:** Quantie is built on local LLM routing (Ollama), state detection from live game signals, task automation, and generated flight reports. No telemetry is faked — crash and event sequences are crew-reported and flagged as such.

## Flight Deck

| Date | Ship / Crew | Route | Outcome | Report |
|------|-------------|-------|---------|--------|
| 2026-12-29 | Cutlass Black — Captain Jack | Drake → Nyx One | Crashed on arrival, while landing | [Open report](flights/2026-12-29-captain-jack-nyx-one/report.html) |
| 2026-12-03 | — | Nyx One | Light beyond the jump | [Open report](flights/2026-12-03-nyx-one/report.html) |

## How to read a report

Open any `report.html` in a browser. Reports are self-contained (inline SVG and base64 assets) with a flight-recorder view that can replay the crew footage in ASCII, block, or original-video mode.

- **2026-12-29 — Captain Jack's Nyx 1 Run:** First flight to Nyx One with Captain Jack at the stick. Quantum jump, golden-hillside arrival, and a crash that happened while coming in to land. The "Original Video" view loads the full flight video.
- **2026-12-03 — Nyx One:** Light beyond the jump, 10m41s run.

## Repository layout

```
flights/
├── 2026-12-29-captain-jack-nyx-one/
│   └── report.html
└── 2026-12-03-nyx-one/
    └── report.html
```

One folder per flight, named `YYYY-MM-DD-captain-or-destination`. Add new flights here and link them in the Flight Deck table above.

## Disclaimer

Observations in these reports are crew-reported reconstructions, not verified telemetry. Quantie assists the pilot; it does not replace the flight recorder or the crew's own account of events.
