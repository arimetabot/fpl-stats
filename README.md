# FPL Edge — Fantasy Premier League Stats

Single-file FPL dashboard. No build step, no dependencies, pure vanilla HTML/CSS/JS.

## Features

| Section | What it shows |
|---------|--------------|
| **Dashboard** | Current GW, deadline countdown, top performers, in-form players |
| **Players** | Full sortable/filterable table — pts, form, ICT, xG, xA, bonus, ownership, value |
| **Captains** | Top 5 picks scored by form + fixture difficulty + ICT + total points |
| **Differentials** | Under-10% owned players with high form or xG — edge picks |
| **Value** | Best points-per-£M at each position (budget gems) |
| **Fixtures** | Upcoming 5 fixtures per team, color-coded by difficulty (green→red) |
| **Transfers** | Most transferred in / out this gameweek |

## Usage

### Browser (CORS auto-handled)
Just open `index.html` in Chrome. The app will first try a direct FPL API call, then auto-fall back to the `corsproxy.io` proxy if blocked.

### Recommended: Run a local server
```bash
# Python 3
python3 -m http.server 8080
# → http://localhost:8080

# Node / npx
npx serve .
```
Running locally avoids any proxy rate limits and loads faster.

## Data Sources

All data from the official FPL public API (no auth required):
- `https://fantasy.premierleague.com/api/bootstrap-static/` — players, teams, gameweeks
- `https://fantasy.premierleague.com/api/fixtures/` — fixtures with difficulty ratings

CORS proxy: `https://corsproxy.io/` (free, no API key)

## Offline / API Down

All sections show placeholder/empty states when the API is unavailable. The error screen includes instructions for running locally or bypassing CORS in Chrome dev mode.
