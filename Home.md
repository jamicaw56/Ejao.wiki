# Ejao

Ejao turns a spare Android phone into a systemwide TCP+UDP proxy over a WiFi Direct hotspot.

- **Phone side**: WiFi Direct AP (own SSID/password) + proxy — SOCKS5 (TCP + UDP, port 1080) **and** plain HTTP (TCP only, port 8282) run together, plus legacy SOCKS4a (port 1081)
- **PC side**: join the hotspot, run [ProxiFyre](https://github.com/wiresock/proxifyre) pointed at `192.168.49.1:1080` (TCP+UDP, IPv4-only) for games/real UDP, or use the built-in Windows HTTP proxy at `http://192.168.49.1:8282` (TCP only)

Get the APK: GitHub → **Releases** → download `ejao.apk` (or update from inside the app).

## How it works (1-2-3)

1. **Phone**: install, grant permissions, set a WiFi password (8-63 chars), tap **START PROXY**. The phone creates a hotspot like `DIRECT-XXEjaoAP` and runs the proxy on it.
2. **PC**: connect to that hotspot with the shown password.
3. **PC**: run **ProxiFyre** so EVERY program goes through the phone — TCP, UDP, DNS. A normal system proxy is NOT enough: most apps (games, UDP apps) ignore it. ProxiFyre uses a packet-filter driver to catch UDP too (needs admin). Proxifier (no driver) only covers TCP — no real game UDP.

## PC clients

### ProxiFyre (recommended for TCP+UDP, incl. games)
1. Install [ProxiFyre](https://github.com/wiresock/proxifyre/releases/latest) (needs admin + Windows Packet Filter driver).
2. Add rule: SOCKS5 `192.168.49.1:1080`, protocols `TCP`+`UDP`, address family `IPv4` only, `bypassLan: true`. **Validate → Apply & Restart** (must say Running).
3. Bypass `192.168.49.0/24` as **Direct** so the panel at `http://192.168.49.1:8283/` stays reachable.
4. Connect to the hotspot, then start ProxiFyre — TCP and UDP now flow through the phone.

TCP-only alternative: [Proxifier](https://www.proxifier.com/) at `192.168.49.1:1080` (no driver, no real game UDP).

Full steps: [PC-Client](https://github.com/jamicaw56/Ejao/wiki/PC-Client).

**Legacy SOCKS4 clients:** Ejao also serves SOCKS4/SOCKS4a on port `1081`. Plain SOCKS4 can't resolve hostnames remotely, so you **must enable the client's SOCKS4a (remote hostname resolving) extension** or it fails with `could not resolve a hostname through SOCKS 4 proxy server`. Details + Proxifier steps: [PC-Client → SOCKS4 / SOCKS4a](https://github.com/jamicaw56/Ejao/wiki/PC-Client#option-3--socks4--socks4a-legacy-clients-tcp-only).

## Config file (phone)

Persisted on the phone:

- Internal (system) copy: `/data/data/com.ejao.proxy/files/Ejao/config.txt` (app-private)
- User-editable mirror: `Android/data/com.ejao.proxy/files/Ejao/config.txt` (visible in a file manager, no root — editing it while running applies live)
- **Uninstall-surviving copy**: `Documents/Ejao/config.txt` (public folder, kept across app reinstalls so your settings come back automatically)

Note: the first two live in app-specific storage and are **wiped on uninstall**. The third copy in `Documents` is what makes your config survive a reinstall.

Format (`key=value`):

```
ssid=EjaoAP
password=                     # 8-63 ASCII chars, required before first start
port=1080                     # SOCKS5 TCP+UDP
band=5                        # 5 = 5 GHz (default), 2.4 = 2.4 GHz, auto = let the phone decide
disable_band_selector=false
proxy_mode=socks5             # legacy hint; proxy_type drives the mode
proxy_type=0                  # 0 = SOCKS5+HTTP (only mode in the UI), 1 = SOCKS5, 2 = HTTP, 3 = Hybrid
http_port=8282
socks4_port=1081
panel_port=8283               # defaults to http_port + 1
backup_panel_port=8284        # defaults to panel_port + 1
panel_enabled=true
require_approval_restart=false
keepalive_url=https://www.google.com/generate_204
keepalive_interval_ms=60000
keep_retrying_reform=false
auto_restart_on_wifi_return=false
update_check_interval_hours=6
```

Constraints enforced by Android:
- SSID gets the required `DIRECT-xy` prefix automatically (e.g. `DIRECT-XXEjaoAP`)
- Password must be **8–63 ASCII characters**
- Port must be 1–65535

## Control panel

The control panel runs on its **own dedicated port** (default **8283** = `http_port + 1`),
served by a separate server with its own thread pool, so it stays responsive
even when the proxy is busy with a heavy page. Open it **directly** in a browser on
the connected PC/device at `http://192.168.49.1:8283/` (or `http://<group-ip>:<panel_port>/`).

Because it is on its own port, a browser that sends *all* traffic through the proxy
must open it directly — add the phone IP to the browser's proxy bypass list, or use
a SOCKS5 client (ProxiFyre / Proxifier, set to bypass the phone subnet so
direct access works). If your browser pushes everything through the proxy, requests
aimed at the phone's own addresses are now **transparently forwarded** to the panel
server, so `http://192.168.49.1:8282/` (or any self-host request) loads the panel
automatically.

- Live status: running state, uptime, mode, **app version**, SSID/password, group IP, client count, **panel port**
  (the panel **auto-refreshes** every 2s via a `/api/status` poll, no manual reload)
- **Restart proxy** button — restarts the proxy + hotspot from the panel. By
  default this runs **immediately** (handy when you can't reach the phone physically);
  tick **Require approval for panel restart** in the app's Keep-Alive tab to gate it
  behind the in-app 10s Approve/Deny prompt instead.
- Edit WiFi band + keep-alive URL/interval live from the browser.

The panel is reachable by **anyone on the WiFi Direct network**, so only enable
it on networks you trust. Disable it with `panel_enabled=false` in config.txt.
It does not affect normal proxy traffic — only requests aimed at the phone's
own address.

**Owner approval:** when approval is required, a settings change or restart
submitted from the panel does NOT apply immediately. Instead the **Ejao app
shows an in-app Approve / Deny prompt**; the change is applied only if the owner
approves within 10 seconds, otherwise the request is silently dropped. This stops
a device on the network from reconfiguring the proxy (e.g. changing the hotspot
password) without the owner's consent.

**Backup panel:** a second tiny panel on `backup_panel_port` (default **8284**)
survives proxy crashes and restarts — if the main proxy or panel dies but WiFi
Direct is still up, open `http://192.168.49.1:8284/` for an emergency restart
button.

## Keep-alive (aggressive battery savers)

- Settings → Apps → Ejao → **Battery optimization: Not optimized**
- **Autostart**: Settings → Apps → Ejao → Autostart → enable
- Lock the app in the recent-apps list (padlock icon) so it isn't swiped away
- Disable aggressive "Smart/Adaptive battery" modes if present; exact menu names vary by phone brand — the app's Keep-Alive tab has shortcuts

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

First install is still via the GitHub **Releases** page; the in-app updater handles everything after that.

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

Background checks (every 6 hours by default, configurable, `0` disables) can
download new releases silently — installing is always your tap.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Pages fail on PC | Phone must show "clients connected: 1"; proxy running |
| No internet while the SOCKS5 client runs | Phone proxy died → stop the client to recover |
| UDP trouble | Use ProxiFyre (Option 1 in PC-Client) with TCP+UDP + IPv4-only — Proxifier has no real game UDP |
| "Device has no WiFi Direct support" | That phone/hardware can't make P2P groups |
| Hotspot SSID changed | Phone prepends `DIRECT-xx` - that's Android's rule |

## FAQ

**Why WiFi Direct instead of a normal hotspot?** A normal Android hotspot
(tethering) is easily detected by carriers as hotspot usage — so it gets
throttled or counts against hotspot data limits. WiFi Direct creates a peer
network that isn't reported the same way, so the carrier can't throttle or
count it as tethering — even if you're not on an unlimited data plan.

**Why a SOCKS5 client (not a plain system proxy)?** System proxy = only apps that consciously use it (browsers). Games, UDP apps and many programs ignore it entirely. ProxiFyre (driver-based) catches everything — TCP, UDP and DNS. Proxifier (no driver) only covers TCP — no real game UDP.

**Ports?** SOCKS5 TCP and UDP on `192.168.49.1:1080` (configurable), HTTP on `192.168.49.1:8282`, SOCKS4a on `192.168.49.1:1081`, and the **control panel** on `192.168.49.1:8283` (own dedicated port, `panel_port`) plus the **backup panel** on `192.168.49.1:8284`.
`192.168.49.1` is the phone's WiFi Direct gateway.

**Does Ejao collect data?** No. There is no telemetry, no analytics, no account — the only network calls the app makes are your proxied traffic, the keep-alive ping, and the GitHub update check.

## Pages

- [Noob-Guide](https://github.com/jamicaw56/Ejao/wiki/Noob-Guide) — every term explained like you're 5 (real-world examples)
- [PC-Client](https://github.com/jamicaw56/Ejao/wiki/PC-Client) — ProxiFyre / SOCKS5, systemwide TCP+UDP (Proxifier = TCP-only)
- [Windows-Connect](https://github.com/jamicaw56/Ejao/wiki/Windows-Connect) — simple built-in HTTP proxy method (TCP only, no UDP)
- [Keep-Alive](https://github.com/jamicaw56/Ejao/wiki/Keep-Alive) — battery savers / autostart
- [Features](https://github.com/jamicaw56/Ejao/wiki/Features) — full feature reference table
