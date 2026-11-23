# Ejao — Feature Reference

Every user-facing and system feature shipped in the Ejao Android app. The app
turns a spare Android phone into a **WiFi Direct hotspot + proxy** so a PC/device
can reach the internet through the phone's mobile-data connection (TCP, and UDP
via SOCKS5).

Status legend: ✅ Stable · 🟡 Validated with caveats

---

## Feature table

| # | Feature | Category | Description | Status / Notes |
|---|---------|----------|-------------|----------------|
| 1 | WiFi Direct hotspot (Group Owner) | Connectivity | Creates a WiFi Direct access point with a custom, changeable SSID + password the client connects to. | ✅ |
| 2 | Custom SSID & password | Connectivity | User-configured hotspot credentials, shown to clients so they can join. | ✅ |
| 3 | WiFi band selection | Connectivity | Pick **5 GHz** (default/faster, shorter range), **2.4 GHz** (farther/older devices), or **Auto**; enforced via reflection on the hidden `groupOwnerBand` field. | ✅ |
| 4 | Disable band selector | Connectivity | Toggle that hides the band dropdown and forces 2.4 GHz (for phones that ignore the chosen band). | ✅ |
| 5 | Hotspot auto-enable | Connectivity | Attempts to turn WiFi on automatically at start (`ensureWifiOn`). | ✅ |
| 6 | Group re-create on inactivity | Connectivity | If Android silently tears down the P2P group, it is recreated in place (same SSID/pass) to keep the AP alive. | ✅ |
| 7 | Cellular egress binding | Connectivity | Proxy traffic is bound to the phone's **mobile data** network, never the WiFi-Direct interface. Resolution order: active network → cached cellular → last-good cellular → system default route. | ✅ |
| 8 | SOCKS5 + HTTP together | Proxy | Runs the SOCKS5 and HTTP proxies together so any client can use whichever it supports. | ✅ |
| 9 | SOCKS5 proxy (TCP + UDP) | Proxy | RFC 1928 server: `CONNECT` (TCP) + `UDP ASSOCIATE`, default port **1080**. | ✅ |
| 10 | SOCKS5 UDP ASSOCIATE | Proxy | UDP relay for SOCKS5 clients; sessions capped at **1024** with a **300s** sweep. | 🟡 Validated end-to-end (use ProxiFyre with TCP+UDP + IPv4-only). Proxifier has no real game UDP. Advanced use only |
| 11 | SOCKS4 / SOCKS4a backward compatibility | Proxy | TCP `CONNECT`-only server so legacy SOCKS4 clients work; also supports SOCKS4a hostnames. Runs on its own port (default **1081**, configurable via `socks4_port`). Uses the same cellular egress + DNS logic as SOCKS5. BIND is rejected. **Note:** plain SOCKS4 cannot resolve hostnames remotely — the client must enable the **SOCKS4a (remote hostname resolving)** extension. See [PC-Client → SOCKS4 / SOCKS4a](https://github.com/jamicaw56/Ejao/wiki/PC-Client#option-3--socks4--socks4a-legacy-clients-tcp-only). | ✅ |
| 12 | HTTP proxy (plain + CONNECT) | Proxy | HTTP proxy: absolute-form requests + `CONNECT` tunnels (HTTPS), default port **8282**. | ✅ |
| 13 | HTTP chunked / Content-Length | Proxy | Handles `Transfer-Encoding: chunked` and `Content-Length` responses. | ✅ |
| 14 | HTTP connection pooling | Proxy | Reuses upstream sockets per host (pool max 48, idle 60s) to cut connect overhead. | ✅ |
| 15 | HTTP DNS cache | Proxy | Caches resolved hosts (TTL 60s) on the egress network to avoid repeated lookups. | ✅ |
| 16 | Stale-egress auto-heal (HTTP) | Proxy | If outbound requests keep failing with no successes for 2 min, the proxy asks the service to restart and re-bind a fresh cellular network. | ✅ |
| 17 | Retry on fresh upstream | Proxy | Safe methods (GET/HEAD/OPTIONS/TRACE) retry once on a fresh socket if the first attempt used a dead pooled connection. | ✅ |
| 18 | Dedicated control-panel server | Panel | The web UI runs on its **own port** (default **8283** = `http_port + 1`) with its own thread pool, fully independent of proxy traffic. | ✅ |
| 19 | Emergency backup panel | Panel | Minimal second panel on `backup_panel_port` (default **8284**), started before the proxies and never stopped by restarts — emergency restart when the main proxy/panel is dead. | ✅ |
| 20 | Panel live status | Panel | Shows status, running, uptime, mode, SSID, password, group IP, clients, open TCP tunnels, version, panel port. Auto-refreshes every 2s. | ✅ |
| 21 | Panel `/api/status` JSON | Panel | Machine-readable status endpoint polled by the page to live-update. | ✅ |
| 22 | Panel restart button | Panel | Restarts the proxy + hotspot from the web UI. | ✅ |
| 23 | Panel settings form | Panel | Edit WiFi band, keep-alive URL + interval live from the browser. | ✅ |
| 24 | In-app owner approval | Panel | Restart/config changes from the panel trigger a **10-second** approve/deny dialog in the app; ignored/denied = dropped. | ✅ |
| 25 | "Require approval for restart" | Panel | Toggle gating panel restarts/changes behind the in-app approval window (or restart immediately when off). | ✅ |
| 26 | Panel reachable by anyone on WiFi | Panel | The control panel is open to any device on the WiFi Direct network (with the approval gate for changes). | ✅ |
| 27 | Panel self-request forwarding | Panel | Requests aimed at the phone's own addresses that arrive on the proxy port are transparently forwarded to the panel server, so the panel loads even when a browser pushes all traffic through the proxy. | ✅ |
| 28 | Aggressive foreground service | Reliability | `START_STICKY` foreground service of type `connectedDevice` so task-killers don't stop it. | ✅ |
| 29 | Wake lock + WiFi high-perf lock | Reliability | Held `PARTIAL_WAKE_LOCK` + `WIFI_MODE_FULL_HIGH_PERF` for the session. | ✅ |
| 30 | Boot auto-start | Reliability | Starts the service on `BOOT_COMPLETED` and after app update (`MY_PACKAGE_REPLACED`). | ✅ |
| 31 | Watchdog (AlarmManager) | Reliability | Pings every **60s** and restarts the service if it should still be running. | ✅ |
| 32 | Battery-exemption shortcut | Reliability | Deep-link to request ignoring battery optimizations. | ✅ |
| 33 | Autostart settings shortcut | Reliability | OEM-specific intents (Honor/Huawei/Xiaomi) to enable autostart. | ✅ |
| 34 | Config: three-tier persistence | Config | Stored in app-private dir, an `Android/data/...` mirror, **and** `Documents/Ejao/config.txt` via MediaStore so it survives uninstall/reinstall. | ✅ |
| 35 | Live config reload (FileObserver) | Config | Editing the external config file triggers a restart to apply changes. | ✅ |
| 36 | UI autosave | Config | Settings auto-save ~1.2s after the last edit to `config.txt`. | ✅ |
| 37 | Configurable ports | Config | SOCKS5 port (default 1080), SOCKS4 port (default 1081, `socks4_port`), HTTP port (default 8282), panel port (default 8283), backup panel port (default 8284). | ✅ |
| 38 | Two tabs + swipe switch | UX | Proxy tab and Keep-Alive tab; horizontal swipe switches between them. | ✅ |
| 39 | Live connection info | UX | App shows SSID, password, SOCKS5/HTTP/panel addresses, clients; notification shows the same + a STOP action. | ✅ |
| 40 | In-app update check + install | UX | Checks GitHub for a newer release, downloads the APK in the background, and launches the installer. Background checks every 6h by default (configurable, `0` disables). | ✅ |
| 41 | Easter egg | UX | 7 quick taps on the status text shows a hidden message. | ✅ |
| 42 | Configurable keep-alive ping | Privacy | Pings a URL on an interval (min 15s) to keep the OS from idling the connection; default `google generate_204`. No identification sent. | ✅ |
| 43 | No telemetry | Privacy | The app collects nothing: no analytics, no accounts, no tracking. The only network calls are your proxied traffic, the keep-alive ping, and the GitHub update check. | ✅ |
| 44 | CI-only signed release | Build | GitHub Actions builds `assembleRelease`, auto-increments the semver tag, signs with the CI keystore, publishes `ejao.apk` + SHA256. | ✅ |
| 45 | Build gating (`[Trigger]`/`[DEBUG]`) | Build | Plain commits are skipped; `[Trigger]` builds+publishes, `[DEBUG]` builds only. | ✅ |

---

## How the pieces fit

- The proxies + both panels start together; the **backup panel** outlives them all.
- The **panel** lives on its own port so a busy proxy tab can never starve it.
- **Reliability** layers (foreground service, wake/WiFi locks, boot + watchdog
  receivers, stale-egress auto-heal) keep the tunnel up on aggressive OEM ROMs.
- **Config** is mirrored into `Documents/` so it outlives an app reinstall, and a
  `FileObserver` hot-reloads edits.
