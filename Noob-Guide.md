# Terms Explained Like You're 5

Every word this project throws at you, explained with everyday examples.
No jargon, promise.

## The phone side

| Term | What it is | Real-world example |
|---|---|---|
| **WiFi Direct** | A way for two devices to talk directly to each other over WiFi, with no router in between | Two walkie-talkies talking to each other — no radio station (router) needed |
| **Hotspot / Tethering** | Sharing your phone's internet with other devices | Turning your phone into a tiny WiFi tower other people connect to |
| **Access Point (AP)** | The "name" your phone broadcasts that other devices join | The door with a sign on it — devices walk in through that door |
| **Group Owner (GO)** | In WiFi Direct, the device that acts like the "boss" of the network | The parent in a group chat who created the group |
| **SSID** | The name of the WiFi network | The name you see in the WiFi list, like `CoffeeShop_WiFi` |
| **Passphrase** | The WiFi password | The door code to get in |
| **Carrier / Provider** | The company that gives your phone its data (Verizon, AT&T, etc.) | The company selling you the road access |
| **Throttling** | When a carrier secretly slows your internet | The toll booth guy making you wait longer if you "abuse" the road |

## The proxy part

| Term | What it is | Real-world example |
|---|---|---|
| **Proxy server** | A middleman that forwards your requests | The butler who takes your letters and delivers them, then brings back the replies — you never talk to the post office yourself |
| **SOCKS5** | A kind of proxy that works at the "traffic" level and can carry anything, including UDP | A courier that carries ANY type of package — boxes, envelopes, liquids |
| **HTTP proxy** | A kind of proxy that only understands web traffic | A courier that ONLY carries envelopes marked "web pages" — everything else gets refused |
| **Port** | A numbered door on a device | `1080` = the door labeled "SOCKS5". The address `192.168.49.1:1080` = "building 192.168.49.1, door 1080" |
| **IP address** | A device's street address on a network | `192.168.49.1` = "House 192.168.49.1, street 49" |
| **Localhost** | This very device | "Here at home" — your own PC talking to itself |

## The traffic part

| Term | What it is | Real-world example |
|---|---|---|
| **TCP** | Internet traffic that checks everything arrived intact | Certified mail — every package gets signed for and re-sent if lost. Slow but reliable. Used by: web pages, downloads, emails |
| **UDP** | Internet traffic that doesn't wait for confirmations | Screaming from a rooftop — it just goes, no receipts. Fast, but if it's lost, it's lost. Used by: games, voice calls, videos |
| **DNS** | The internet's phonebook — turns names into numbers | `youtube.com` → `142.250.x.x` |
| **System proxy** | A proxy setting that only SOME programs bother to use | A sign on the door: "take the tunnel" — polite apps follow it, rude apps ignore it |
| **TUN mode** | A virtual network card that captures ALL traffic of every program | Rerouting the whole street, not just the people who read the sign — nobody can miss it |
| **ICMP** | Ping / network-status messages | Knocking on the door to check if someone's home |
| **UDP ASSOCIATE** | The SOCKS5 way of carrying UDP through a proxy | A dedicated pigeonhole for fast, unconfirmed packages |
| **Tunnel (CONNECT)** | A direct pipe through the proxy to one destination | A private elevator straight from your building to the bank — nobody sees what's inside |

## The app part

| Term | What it is | Real-world example |
|---|---|---|
| **Foreground service** | A task the phone shows in a notification and won't easily kill | A worker with a visible badge — the security guard won't throw them out |
| **Wake lock** | Prevents the phone from sleeping while running | Tapping the screen so it never goes to sleep |
| **WiFi lock** | Prevents the phone from dropping WiFi to save battery | Putting a "don't unplug me" sticker on the router |
| **START_STICKY** | If the system kills the app, it restarts automatically | The worker who comes back to the office on their own |
| **Autostart** | Lets the app launch itself after a reboot | A plant that waters itself |
| **Battery optimization** | A phone feature that kills background apps to save battery | A landlord who evicts anyone they think isn't paying rent — even if they are |
| **Keep-Alive** | Settings that stop the phone from killing the app | Putting your name on the lease so you don't get evicted |

## The silly-stuff part

| Term | What it is | Real-world example |
|---|---|---|
| **GitHub Actions / CI** | A robot that builds the app automatically whenever you push code | A factory that auto-starts production when you send the blueprints |
| **Release / APK** | The final installable file | The finished product off the factory line |
| **Wiki** | The project's manual | The instruction booklet that comes with a product |

---

**The whole thing in one sentence:**
Your phone becomes a "private road" (WiFi Direct) that the carrier can't watch
(a normal hotspot would be), with a "butler" (SOCKS5) inside that passes every
package (TCP + UDP) between your PC and the internet.