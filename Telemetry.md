# Telemetry dashboard

The telemetry collector (`collector_url`, default `https://ejao-telemetry.ejao.workers.dev`) ships a small web dashboard showing proxy health from your phone(s): tunnels, CONNECT requests, heartbeats, and P2P group drops.

![Telemetry dashboard](TelemetrySite.png)

*The dashboard: batches of proxy-health events shown as cards. No browsing history is stored.*

## How events are collected (batching)

To avoid flooding the collector, the app no longer sends one request per event. Instead every event is appended as a readable line into an in-memory **batch** together with running aggregate counters (per-event counts, total bytes up/down, failure count). The whole batch is shipped as **one request every 10 minutes** to the `/collect_batch` endpoint, which stores it as a single row plus the full text log. 10k events become ~144 rows/day, so storage stays bounded.

## The dashboard

- **Batch cards** — each 10-minute window is one card showing device, time, log count, bytes sent/received, failures, and a per-event breakdown (chips). New cards stream in automatically (5s poll).
- **View log** — opens a readable, in-page view of that batch's text log (no JSONL, no download): a metadata header (device, android, app, time window, totals) followed by the raw log lines.
- **Request realtime snapshot** — drops a "flush now" command for every phone. The app polls for it every ~20s, interrupts its 10-minute timer, and ships the current buffer immediately, so you get a fresh batch within seconds on demand.

## What the log lines mean

- `http_tunnel` / `http_request` — each proxied connection: port, bytes up/down, latency (`lat`) and first-byte time (`fb`).
- `heartbeat` — uptime, client count, mode, battery and charging state.
- `p2p_group_recreated` — why the WiFi Direct group was rebuilt (e.g. `inactivity_drop`).
- `proxy_started` / `proxy_stopped` — mode and ports when the proxy (re)starts.

## Privacy

Destination hosts (the sites you visit) are **never collected or stored** — only connection health (ports, bytes, latency, status codes) and aggregate counts. There is no browsing history in the telemetry, so it can't leak the domains you visited.
