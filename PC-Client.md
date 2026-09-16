# PC Client Setup

The easy way to get systemwide internet (TCP **and** UDP) through the phone — no
virtual network card / TUN driver needed.

**Recommended: Proxifier** — a SOCKS5 client for Windows that routes every
program's traffic (TCP + UDP, including DNS) through the phone's SOCKS5 proxy.
Unlike a TUN-based client it doesn't need admin or a kernel driver, and UDP
works out of the box.

> ⚠️ **UDP is for advanced users.** It's validated end-to-end, but only enable
> the **UDP** option in Proxifier if you know what you're doing (e.g. games,
> voice, DNS-over-UDP). Plain browsing only needs TCP.

## Option 1 — Proxifier (recommended, simple)

### Step 1: Download
[proxifier.com](https://www.proxifier.com/) — install the standard build
(free 31-day trial; any SOCKS5-capable client works the same).

### Step 2: Add the phone as a SOCKS5 proxy
1. Open Proxifier → **Profile → Proxy Servers → Add**.
2. Set:
   - **Address:** `192.168.49.1`
   - **Port:** `1080`
   - **Protocol:** `SOCKS5`
   - Tick **UDP** (enables UDP ASSOCIATE so games/voice/DNS work)
3. Click **OK**, then **Check** to confirm it connects, then **OK** again.

### Step 3: Route all traffic through it
1. **Profile → Proxification Rules** → select the default `Direct` rule and set
   its **Action** to the `192.168.49.1:1080` proxy (or just set the proxy server
   as the default for all apps).
2. Make sure the rule covers `Any` application and `All` target hosts.
3. Connect your PC to the phone's WiFi Direct hotspot first, then start
   Proxifier — every program (browser, games, Discord, etc.) now goes through
   the phone with both TCP and UDP.

> Tip: add the phone subnet (`192.168.49.0/24`) as a **Direct** rule so you can
> still reach the control panel at `http://192.168.49.1:8283/` without looping.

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
Same as Option 1 Step 3 — point the default rule at `192.168.49.1:1081`.
Remember: **TCP only**, no UDP. Prefer **SOCKS5 (Option 1)** unless your client
has no SOCKS5 support.

## Option 2 — Manual Windows proxy (TCP only, no UDP)

Windows Settings → Network & internet → Proxy → Manual proxy:
- Address `192.168.49.1`, Port `8282`, HTTP
- ⚠️ TCP only: browsers yes, games / Discord voice / UDP apps **no**
- Full guide with screenshots: [Windows-Connect](https://github.com/mjoohos23/Ejao/wiki/Windows-Connect)

## Why a SOCKS5 client (not a plain system proxy)?

Plain "system proxy" only catches apps that consciously use it. A SOCKS5 client
like Proxifier intercepts all traffic of every program (TCP, UDP, DNS) and
forwards it through the phone's SOCKS5 server on port `1080` — so UDP works
without any TUN driver.
