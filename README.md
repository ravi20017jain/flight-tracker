# Flight Status Checker

A single-page, mobile-friendly flight status checker. One `index.html` (inline CSS/JS), no build step, no API keys, no external services.

Type a flight number (e.g. `AI101`) to see airline, route, scheduled vs. estimated times, status (On time / Delayed / Landed) and delay in minutes. Unknown flight numbers get a friendly message.

## Run it

Browsers block `fetch` of local files, so serve the folder over HTTP:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Data

All data is made up and lives in `flights.json` (12 sample flights: AI101, AI202, 6E345, 6E512, UK811, SG207, QP1408, EK501, BA142, LH760, SQ422, AA100). To add a flight, append an object with the same fields. Times are `HH:MM`, local to each airport.
