Ejao turns a spare Android phone into a systemwide TCP+UDP proxy over a WiFi Direct hotspot.

- **Phone side**: WiFi Direct AP (own SSID/password) + proxy running in **Auto mode** — SOCKS5 (TCP + UDP, port 1080) **and** plain HTTP (TCP only, port 8282) start together, so clients pick whichever they support (no manual switch)
- **PC side**: join the hotspot, run a SOCKS5 client like **Proxifier** pointed at `192.168.49.1:1080` (SOCKS5, UDP enabled) or use the built-in Windows HTTP proxy at `http://192.168.49.1:8282` (TCP only) — both are available in Auto mode. UDP is validated but **advanced-only** — enable it only if you know what you're doing.

Get the APK: GitHub → **Actions** tab → latest build → download `ejao.apk`.

## How it works (1-2-3)

1. **Phone**: install, grant permissions, set a WiFi password (8-63 chars), tap **START PROXY**. The phone creates a hotspot like `DIRECT-SAEjaoAP` and runs the proxy on it in **Auto mode** (both SOCKS5 and HTTP start together).
2. **PC**: connect to that hotspot with the shown password.
3. **PC**: run a SOCKS5 client like **Proxifier** so EVERY program goes through the phone — TCP, UDP, DNS. A normal system proxy is NOT enough: most apps (games, UDP apps) ignore it. A SOCKS5 client intercepts all traffic (no virtual network card / TUN driver needed).

## PC clients

### Proxifier (recommended - no driver needed)
1. Install [Proxifier](https://www.proxifier.com/).
2. **Profile → Proxy Servers → Add**: Address `192.168.49.1`, Port `1080`, Protocol `SOCKS5`, tick **UDP**.
3. **Profile → Proxification Rules**: set the default action to that proxy (covers all apps / all hosts). Add `192.168.49.0/24` as **Direct** so the panel stays reachable.
4. Connect to the hotspot, then start Proxifier — TCP and UDP now flow through the phone.

Full steps: [PC-Client](https://github.com/mjoohos23/Ejao/wiki/PC-Client).

**Legacy SOCKS4 clients:** Ejao also serves SOCKS4/SOCKS4a on port `1081`. Plain SOCKS4 can't resolve hostnames remotely, so you **must enable the client's SOCKS4a (remote hostname resolving) extension** or it fails with `could not resolve a hostname through SOCKS 4 proxy server`. Details + Proxifier steps: [PC-Client → SOCKS4 / SOCKS4a](https://github.com/mjoohos23/Ejao/wiki/PC-Client#option-3--socks4--socks4a-legacy-clients-tcp-only).

## Config file (phone)

Persisted on the phone:

- Internal (system) copy: `/data/data/com.ejao.proxy/files/Ejao/config.txt` (app-private)
- User-editable mirror: `Android/data/com.ejao.proxy/files/Ejao/config.txt` (visible in a file manager, no root)
- **Uninstall-surviving copy**: `Documents/Ejao/config.txt` (public folder, kept across app reinstalls so your settings come back automatically)

Note: the first two live in app-specific storage and are **wiped on uninstall**. The third copy in `Documents` is what makes your config survive a reinstall.

Format (`key=value`, edited externally = auto-applied while running):

```
ssid=EjaoAP
password=                     # 8-63 ASCII chars, required before first start
port=1080
band=5                       # 5 = 5 GHz (default), 2.4 = 2.4 GHz, auto = let the phone decide
disable_band_selector=false
proxy_mode=socks5            # legacy hint; effective mode is driven by proxy_type
proxy_type=0                 # 0 = Auto (SOCKS5+HTTP, default), 1 = SOCKS5, 2 = HTTP, 3 = Hybrid
http_port=8282
panel_port=8283              # defaults to http_port + 1
telemetry_prompted=false
telemetry_enabled=false
collector_url=https://ejao-telemetry.ejao.workers.dev
collector_token=
keepalive_url=https://www.google.com/generate_204
keepalive_interval_ms=60000
panel_enabled=true
require_approval_restart=false
update_check_interval_hours=6
```

`proxy_type` (optional): `0` = **Auto (SOCKS5 + HTTP, default)**, `1` = SOCKS5, `2` = HTTP, `3` = Hybrid (SOCKS5 + HTTP). The in-app picker now only offers Auto; the other values are kept for backward-compatible config files.

Constraints enforced by Android:
- SSID gets the required `DIRECT-xy` prefix automatically (e.g. `DIRECT-SAEjaoAP`)
- Password must be **8–63 ASCII characters**
- Port must be 1–65535

## Control panel

The control panel runs on its **own dedicated port** (default **8283** = `http_port + 1`),
served by a separate `PanelServer` with its own thread pool, so it stays responsive
even when the proxy is busy with a heavy page. Open it **directly** in a browser on
the connected PC/device at `http://192.168.49.1:8283/` (or `http://<group-ip>:<panel_port>/`).

Because it is on its own port, a browser that sends *all* traffic through the proxy
must open it directly — add the phone IP to the browser's proxy bypass list, or use
a SOCKS5 client like Proxifier (which can be set to bypass the phone subnet so
direct access works). If your browser pushes everything through the proxy, requests
aimed at the phone's own addresses are now **transparently forwarded** to the panel
server, so `http://192.168.49.1:8282/` (or any self-host request) loads the panel
automatically — there is no separate "panel moved" page anymore.

- Live status: running state, uptime, mode, **app version**, SSID/password, group IP, client count, **panel port**
  (the panel **auto-refreshes** every 5s via a `/api/status` poll, no manual reload)
- **Restart proxy** button — restarts the proxy + hotspot from the panel. Off by
  default this runs **immediately** (handy when you can't reach the phone physically);
  tick **Require approval for panel restart** in the app's Misc tab to gate it
  behind the in-app 10s Approve/Deny prompt instead.
- Edit keep-alive URL + interval, telemetry and panel
  toggles — changes apply **live** (no restart needed)

The panel is reachable by **anyone on the WiFi Direct network**, so only enable
it on networks you trust. Disable it with `panel_enabled=false` in config.txt
or via the panel's own checkbox. It does not affect normal proxy/CONNECT traffic
— only requests aimed at the proxy's own address.

**Owner approval:** any settings change submitted from the panel does NOT apply
immediately. Instead the **Ejao app shows an in-app Approve / Deny prompt**; the
change is applied only if the owner approves within 10 seconds, otherwise the
request is silently dropped. This stops a device on the network from reconfiguring
the proxy (e.g. changing the hotspot password) without the owner's consent.

## Keep-alive (aggressive battery savers)

- Settings → Apps → Ejao → **Battery optimization: Not optimized**
- **Autostart**: Settings → Apps → Ejao → Autostart → enable
- Lock the app in the recent-apps list (padlock icon) so it isn't swiped away
- Disable aggressive "Smart/Adaptive battery" modes if present; exact menu names vary by phone brand — the app's Misc tab has shortcuts

The app also sends a **network heartbeat** — while the proxy runs it pings
`keepalive_url` every `keepalive_interval_ms` (default 60000) so the OS sees
ongoing traffic and is less likely to idle / Doze / kill it. By default this is
`https://www.google.com/generate_204` — the same lightweight connectivity-check
endpoint Android itself uses (a tiny `HEAD` request that returns an empty 204).
No identification or payload is sent; it just generates traffic. You can point
it at any URL you like. This is a supplement to the foreground service, not a
replacement.

## Updating (in-app)

Ejao can update itself — no need to hunt for the APK each time.

1. Open the app → **Keep-Alive** tab → **CHECK FOR UPDATES**.
2. It asks GitHub for the latest release tag and compares it to the app's own
   version. If you're current, it just says so.
3. If a newer version exists, it **downloads `ejao.apk` in the background**
   (progress shows as a percentage) into the app's private storage.
4. When the download finishes it **opens the system installer**. You tap
   **Install** once — that's the only manual step (Android doesn't allow fully
   silent installs without root / device-owner).
5. After install the proxy **auto-resumes** if it was running, because every
   release is signed with the same key and installs **in place** — your
   `config.txt` settings are kept and no uninstall is needed.

First install is still via the GitHub **Releases** page (or Actions → latest
build → `ejao.apk`); the in-app updater handles everything after that.

**Flow:**

```
Tap CHECK FOR UPDATES
        │
        ▼
  GET /repos/.../releases/latest  ──► compare tag vs installed version
        │
        ├── up to date ─────────────►  "You're on the latest version"
        │
        └── newer available ───────►  download ejao.apk (shows %)
                                          │
                                          ▼
                                  open system installer
                                          │
                                          ▼
                                  you tap Install (manual)
                                          │
                                          ▼
                                  app updates in place,
                                  proxy auto-resumes
```

## Telemetry

Opt-in, anonymous. Sent only if you agree: device model, Android version, app version, proxy success/errors, and a 30-minute heartbeat while the app is open. Events are **batched** into a readable text log shipped to the collector every 10 minutes (or on demand), so the dashboard stays bounded. Never SSID, password, IPs or personal data. Disable anytime via `telemetry_enabled=false` in config.txt.

See the [Telemetry dashboard](https://github.com/mjoohos23/Ejao/wiki/Telemetry) page for what the collector's web view looks like.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Pages fail on PC | Phone must show "clients connected: 1"; proxy running |
| No internet while the SOCKS5 client runs | Phone proxy died → stop the client to recover |
| UDP trouble | In Proxifier, make sure the proxy server has **UDP** ticked under Profile → Proxy Servers |
| "Device has no WiFi Direct support" | That phone/hardware can't make P2P groups |
| Hotspot SSID changed | Phone prepends `DIRECT-xx` - that's Android's rule |

## FAQ

**Why WiFi Direct instead of a normal hotspot?** A normal Android hotspot
(tethering) is easily detected by carriers as hotspot usage — so it gets
throttled or counts against hotspot data limits. WiFi Direct creates a peer
network that isn't reported the same way, so the carrier can't throttle or
count it as tethering — even if you're not on an unlimited data plan.

**Why a SOCKS5 client (not a plain system proxy)?** System proxy = only apps that consciously use it (browsers). Games, UDP apps and many programs ignore it entirely. A SOCKS5 client like Proxifier catches everything — TCP, UDP and DNS.

**Ports?** SOCKS5 TCP and UDP on `192.168.49.1:1080` (configurable), HTTP on `192.168.49.1:8282`, and the **control panel** on `192.168.49.1:8283` (own dedicated port, `panel_port`).
`192.168.49.1` is the phone's WiFi Direct gateway.

## Pages

- [Noob-Guide](https://github.com/mjoohos23/Ejao/wiki/Noob-Guide) — every term explained like you're 5 (real-world examples)
- [PC-Client](https://github.com/mjoohos23/Ejao/wiki/PC-Client) — Proxifier / SOCKS5, systemwide TCP+UDP
- [Windows-Connect](https://github.com/mjoohos23/Ejao/wiki/Windows-Connect) — simple built-in HTTP proxy method (TCP only, no UDP)
- [Keep-Alive](https://github.com/mjoohos23/Ejao/wiki/Keep-Alive) — battery savers / autostart
- [Features](https://github.com/mjoohos23/Ejao/wiki/Features) — full feature reference table
- [Telemetry](https://github.com/mjoohos23/Ejao/wiki/Telemetry) — what the collector dashboard looks like