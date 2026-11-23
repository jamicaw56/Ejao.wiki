# PC Client Setup

Systemwide internet through the phone via its SOCKS5 proxy (`192.168.49.1:1080`).

- **Games / real UDP:** use **ProxiFyre** (Option 1). It uses a driver (Windows Packet Filter / NDISAPI) so UDP actually gets routed.
- **Browsing / TCP-only:** **Proxifier** is fine (Option 2), but it does **not** give real UDP for games — don't rely on its UDP checkbox for gaming.

> ⚠️ **Ejao egress is IPv4-only.** It drops IPv6 targets (no fragmentation, no IPv6). In any client, restrict to **IPv4** and disable IPv6 on the PC WiFi adapter if UDP keeps spinning.

## Option 1 — ProxiFyre (recommended for TCP+UDP, incl. games)

Transparent TCP+UDP SOCKS5 proxifier for Windows, per-app rules. Open-source: [wiresock/proxifyre](https://github.com/wiresock/proxifyre).

### Step 1: Download + install

1. Get it from [ProxiFyre Releases](https://github.com/wiresock/proxifyre/releases/latest) — use the arch-matched `-setup.exe` (recommended, pulls Visual C++ + Windows Packet Filter as needed).
2. Requirements: .NET Framework 4.7.2+ (4.8.1+ on ARM64), **run as admin**. The installer registers `ProxiFyreService` but leaves it stopped until config is valid. Packages are unsigned — verify the `.sha256` sidecar if you care.

### Step 2: Point it at the phone

1. Connect the PC to the phone's WiFi Direct hotspot first.
2. Open **ProxiFyre** from Start Menu → add a routing rule:
   - **SOCKS5 endpoint:** `192.168.49.1:1080` (must be IPv4 literal — Ejao requirement)
   - **Protocols:** `TCP` + `UDP`
   - **Address families:** `IPv4` only (Ejao has no IPv6 egress)
   - **Apps:** your game .exe, or catch-all `""` last for everything
   - **Bypass LAN:** ON (or exclude `192.168.49.0/24` so `http://192.168.49.1:8283/` panel stays direct)
3. Minimal `app-config.json` equivalent beside `ProxiFyre.exe`:
   ```json
   {
     "bypassLan": true,
     "proxies": [
       {
         "appNames": [""],
         "socks5ProxyEndpoint": "192.168.49.1:1080",
         "supportedProtocols": ["TCP", "UDP"],
         "supportedAddressFamilies": ["IPv4"]
       }
     ]
   }
   ```
4. **Validate**, then **Apply & Restart**. Header must say **Running**.

Full reference: [ProxiFyre config docs](https://github.com/wiresock/proxifyre/blob/main/docs/configuration.md).

## Option 2 — Proxifier (TCP-only, no real UDP for games)

[proxifier.com](https://www.proxifier.com/) (paid, 31-day trial). Works for browsers / TCP apps, no admin/driver needed — but **do not expect game UDP through it**.

1. **Profile → Proxy Servers → Add:**
   - **Address:** `192.168.49.1`, **Port:** `1080`, **Protocol:** `SOCKS5`
2. **Profile → Proxification Rules:** default `Direct` → Action `192.168.49.1:1080`, covering `Any` app / `All` hosts.
3. Add `192.168.49.0/24` as **Direct** so the panel at `http://192.168.49.1:8283/` stays reachable.

If you need UDP (games, voice, DNS-over-UDP, QUIC), use Option 1 instead.

## Option 3 — SOCKS4 / SOCKS4a (legacy clients, TCP only)

If your client can only speak SOCKS4 (no SOCKS5), Ejao runs a SOCKS4 server
on its own port — default **1081** (configurable via `socks4_port`). It is
TCP `CONNECT` only (no BIND, no UDP) and uses the **same** cellular egress and
DNS resolution as the SOCKS5 server, so it routes over the phone's data
connection identically.

> ⚠️ **You must enable the SOCKS4a extension (remote hostname resolving).**
>
> This is **not a Ejao bug** — it is a hard limitation of the SOCKS4 protocol
> itself. Plain SOCKS4 has **no field for a hostname**: the *client* is expected
> to resolve the target to an IP before contacting the proxy. When you run the
> Proxifier "Check" and see:
>
> ```
> [..] Starting: Test 2: Connection through the Proxy Server
> [..] Error: could not resolve a hostname through SOCKS 4 proxy server.
>        Please enable SOCKS 4a extension or specify the IP address of the target host.
> ```
>
> …that means the PC itself couldn't resolve the hostname locally (e.g. all DNS
> is supposed to go through the proxy, or direct DNS is blocked). SOCKS4 has no
> way to ask the proxy to do the lookup.
>
> **Fix:** tick **SOCKS 4a** in the client so it sends the hostname to the proxy
> and lets **Ejao resolve it on the phone's cellular network**. In Proxifier:
> *Profile → Proxy Servers → Add → Protocol `SOCKS 4` → tick **SOCKS 4a
> extension (remote hostname resolving)***. With it on, Test 2 passes:
>
> ```
> [..] Connection to www.google.com:80 established through the proxy server.
> [..] Test passed.
> ```
>
> If you genuinely can't enable SOCKS4a, the only workaround is to give the
> client a target **IP address** directly instead of a hostname.

### Step 1: Add the phone as a SOCKS4 proxy
1. Proxifier → **Profile → Proxy Servers → Add**.
2. Set:
   - **Address:** `192.168.49.1`
   - **Port:** `1081`
   - **Protocol:** `SOCKS 4`
   - **SOCKS 4a extension (remote hostname resolving):** ✅ ticked
3. Click **OK**, then **Check** — Test 2 must pass (with the extension on).

### Step 2: Route traffic
Same as Option 2 — point the default rule at `192.168.49.1:1081`.
Remember: **TCP only**, no UDP. Prefer **ProxiFyre (Option 1)** unless your client
has no SOCKS5 support.

## Option 4 — Manual Windows proxy (TCP only, no UDP)

Windows Settings → Network & internet → Proxy → Manual proxy:
- Address `192.168.49.1`, Port `8282`, HTTP
- ⚠️ TCP only: browsers yes, games / Discord voice / UDP apps **no**
- Full guide with screenshots: [Windows-Connect](https://github.com/jamicaw56/Ejao/wiki/Windows-Connect)

## Why ProxiFyre for UDP (not a plain system proxy)?

Plain "system proxy" only catches apps that consciously use it. Games and most UDP apps ignore it entirely.

- **ProxiFyre** installs a packet-filter driver, so it can transparently catch TCP **and** UDP per-app and forward it through the phone's SOCKS5 `1080` — this is what games need.
- **Proxifier** (no driver) is fine for TCP, but does not deliver real game UDP — use Option 1 for that.
