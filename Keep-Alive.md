# Keep-Alive

The phone must keep running the proxy in the background, but battery savers
and ROMs aggressively kill apps. Do these once after installing:

1. **Battery optimization** → not optimized
   - Android Settings → Apps → Ejao → Battery → "Not optimized"
   - Or in the app: Keep-Alive tab → **REQUEST BATTERY EXEMPTION**
2. **Autostart** — allow the app to auto-start
   - Android Settings → Apps → Ejao → Autostart → enable
   - Or in the app: Keep-Alive tab → **AUTOSTART SETTINGS**
   - If the button doesn't open the right page, find it manually (menu name
     varies by brand: "Autostart", "Startup manager", "Background apps")
3. **Lock in recent apps** — open the app, swipe recent, tap the padlock icon
   so it can't be swiped away
4. **Disable smart/adaptive battery** for the app if your ROM has it
5. Optional: keep WiFi on when screen off — Battery → WiFi sleep policy → never

The proxy runs as a **foreground service** with a persistent notification
(that's what keeps it alive while the screen is off). If your ROM still kills
it, check the notification permission is granted (Android 13+).

## Update checker

The Keep-Alive tab also has a **CHECK FOR UPDATES** button. Tapping it compares
your installed version against the latest GitHub release; if a newer one exists
it downloads the APK in the background and opens the system installer for a
one-tap install. Your proxy auto-resumes after updating. Background checks run
every 6 hours by default (change it with the check-frequency dropdown, or set
`update_check_interval_hours=0` in config.txt to turn them off). See
[Home → Updating](https://github.com/jamicaw56/Ejao/wiki/Home#updating-in-app)
for the full flow.
