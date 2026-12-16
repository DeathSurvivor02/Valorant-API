# Valorant-API

Node.js and Express REST service for Valorant player profiles, competitive rank/MMR, act history and recent match stats, with a standalone frontend in `public/index.html`.

Full data needs a HenrikDev API key. With a Riot key you get basic account and match-list data only, and with no key it serves clearly labelled sample data (see [Provider modes](#provider-modes)).

## Provider modes

The provider is chosen from environment variables on every request, in this order:

| Mode | When | `/api/player/:name/:tag` | `/api/matches/:name/:tag` |
| :--- | :--- | :--- | :--- |
| `henrik` | `HENRIK_API_KEY` is set | Account, level, current rank/MMR, peak rank, last 4 acts | Per-match map, mode, agent, result, rounds, ACS, K/D, headshot %, duration, server |
| `riot` | `RIOT_API_KEY` is set and `HENRIK_API_KEY` is not | Account only: name, tag, `puuid` | Riot's raw match list (match IDs and start times). No per-match stats |
| `demo` | Neither key is set | Static sample player | Static sample matches |

Notes:

* The Riot mode uses the North America endpoints only (`americas` for accounts, `na` for matches). The `region` parameter is echoed back but does not change which Riot host is called.
* Demo mode returns made-up data with `"mode": "demo"` in the response. It never calls an upstream API.

## Endpoints

* `GET /` - Serves the standalone web UI (`public/index.html`)
* `GET /api` - API overview: provider, mode (`live` or `demo`), default player, and endpoint list
* `GET /api/health` - `{ status, mode, provider, defaultPlayer, timestamp }`, where `mode` is `live` or `demo` and `provider` is `henrik`, `riot` or `demo`
* `GET /api/player` - Default player profile (`DeathSurviver#Death`, configurable via `.env`)
* `GET /api/player/:name/:tag` - Player profile (see the table above)
* `GET /api/matches` - Default player recent matches
* `GET /api/matches/:name/:tag` - Recent matches (see the table above)

Query parameters:

| Parameter | Applies to | Default | Behaviour |
| :--- | :--- | :--- | :--- |
| `region` | player, matches | `na` | In `henrik` mode, `/player` uses the region reported by the account lookup, and `/matches` does the same when `region=auto`. `na1` is normalized to `na`. |
| `size` | matches | `5` | Number of matches, clamped to 1-10 |
| `mode` | matches | `all` | Filter matches by game mode (`competitive`, `unrated`, `deathmatch`, `teamdeathmatch`, `swiftplay`, `spikerush`, `premier`, `escalation`, `replication`, `snowball`, `custom`). |

Upstream calls time out after 8 seconds and return HTTP 504. Other upstream errors keep their status code, except 401 and 403, which are returned as 502. There is no rate limiting or caching in this service, so the upstream provider's own limits apply.

## Getting Started

Requires Node.js 18 or newer (the service uses the built-in `fetch`).

1. Install dependencies:
   ```bash
   npm install
   ```

2. Configure environment variables in `.env` (optional; the service runs in `demo` mode if no key is set):
   ```ini
   HENRIK_API_KEY=your_henrikdev_api_key
   # or
   RIOT_API_KEY=your_riot_api_key
   # optional default player (defaults to DeathSurviver#Death in na)
   DEFAULT_PLAYER_NAME=DeathSurviver
   DEFAULT_PLAYER_TAG=Death
   DEFAULT_PLAYER_REGION=na
   # optional, defaults to 3000
   PORT=3000
   ```

3. Start the server:
   ```bash
   npm run dev
   # or
   npm start
   ```

4. Open `http://localhost:3000/` in your browser or query `http://localhost:3000/api/health`.

## Deployment

Configured for Vercel via `vercel.json`, which routes `/api` and `/api/*` to `api/index.js`. Set `HENRIK_API_KEY` (or `RIOT_API_KEY`) in Vercel Project Settings -> Environment Variables for live data. Without a key the deployment serves demo data.
