# FRONTEX v0.24.6 — D-scan monitor

Private development build, for owner acceptance before distribution.

## Launch D-scan only
From FRONTEX.exe, select a profile, choose Windows app or Browser and click **Connect & launch D-scan only**. The dedicated scanner opens without starting the atlas UI. A new connector requires fresh verification; a running profile uses its existing local session. Click Start monitor yourself. Close the scanner to stop polling, and keep the launcher running for the connection. To open both applications, use the other product button in the launcher. Run just one continuous scanner per browser profile and local origin; Web Locks enforce that when available, while the connector retains its shared read lock/rate limits.

## Install and use
1. Back up your existing workspace and close the old FRONTEX launcher and application.
2. Extract the matching edition into a new folder. Keep the previous version until you've tested the new build.
3. Open FRONTEX.exe, choose the same local profile, and connect & launch. No new game permissions are requested by the scanner.
4. Click **D-scan** in the Game Link bar, or **Local system → D-scan monitor**.
5. Choose **Detach ↗** to open a resizable independent window. The browser may open a tab instead depending on its popup settings. The original dialog stops monitoring when closed. Click **Start monitor** in the new window.
6. Select an NPC or pilot marker (or its directory row) to see its contact intel. Use the contact type filter, Names checkbox and FIT/zoom controls. Open **Desktop alerts**, choose **Enable Windows alerts**, then **Test alert**. No browser permission or administrator elevation is needed. If a notification is not visible, choose **Windows settings**, turn on Notifications and check Do not disturb. Windows controls delivery and sound.
7. Select a distance filter or keep All visible ships. The filter is evaluated on reported distances; it does not configure your ship's sensors. The CLOSE/FAR and zoom controls separately change the displayed radius.
8. Keep the launcher and the scanner open. Use **Stop monitor** when finished.

## v0.24.6 — Stability update
- Opening Desktop alerts refreshes the current connector notification state without reading the game. Replaced sessions clear earlier contacts and require a fresh monitor start. Native alert queue recovery handles failed Windows message submission.

## v0.24.5 — Compact MUD tactical layout and guided tour
- Single status strip with threat/pilot/unknown counts, compact map and directory, desktop alert menu and collapsible history.
- Rapid stop/restart queues a fresh read, session changes clear contact evidence, filter changes re-baseline without repeating existing threat alerts, and matched overview distances fill otherwise missing ship distance.
- Guide button opens the pointer walkthrough in the main dialog or detached scanner.

## Native Windows alerts and tactical map
- CLOSE focuses on a 10 km linear map radius. FAR uses a 1,000 km compressed radius. Choose FIT for observed contacts, use the radius selector, zoom buttons or scroll wheel. Zoom changes the display only, never game sensor range or availability.
- Layer toggles for rocks/deposits, structures, gates and wrecks/debris. Rocks, structures and gates are enabled by default; wrecks and environment labels are off by default to avoid clutter. Use the directory filter for pilots, NPCs, threats, unidentified ships or an environment category.
- Ships and environment use exact-ID matched overview bearings. Unmatched rocks/structures can be listed without a marker. No full-system positional inference. An explicitly classified environment object never contributes to a ship threat alert.
- Red requires explicit hostility or an attack on your own ship. The observed Ghost Protocol ship schema includes attacking_me and targeting_me, not confirmed combat between third parties. FRONTEX does not claim other-player/NPC attack detection until a verified observation source is available.
- New automated tests verify layers, physical range boundaries, no invented positions, and noncombat objects do not change threat counts. Previous real exports yielded rocks, wrecks and gates; actual structure positioning and combat alert delivery remain to be tested live.

## What's new
- Passive, read-only 2D contact map, contact directory and inspector. Not an active in-game directional scan. The map joins list_ships with list_overview by exact ball ID, using reported azimuth and distance together from the overview. It never invents a bearing. Elevation is shown in the inspector, not projected. Distance scaling is logarithmically compressed; heading reference is not independently verified.
- Current observed solar system, contact / reported pilot label, ship type, reported NPC status, direct attack and targeting evidence, explicit hostility and reported relative distance. Unknown facts stay unknown.
- Alert history for explicitly hostile or attacking contacts, targeting reports and newly visible identified non-NPC pilots. Initial observations establish the pilot baseline, while existing reported threats may alert immediately.
- Distance thresholds of 10 km, 100 km, 1,000 km or 100,000 km; unknown distances only appear in the unfiltered view.
- Optional native Windows notification-area alerts, subject to Windows settings. Enable, disable, test, and open Settings inside D-scan. Shell acceptance is not proof that a notification was visible.
- Roughly 15-second interval after a read completes. All reads share the existing connector lock and the scanner is limited to one start per 10 seconds across windows. Busy reads retry after four seconds; rate-limited reads retry after eleven seconds. During contention, the last still-fresh observation is retained with explicit last-read status and time; stale observations are historical; invalid or disconnected reads stop monitoring; old observations are visibly historical.
- In-memory history only; no saved player tracking, no external transmission, no ship movement, combat, scans or other game actions.

## Important evidence limits
- Ghost Protocol's list_ships results are bounded by what the current game client reports. Your earlier exports contained precise contact IDs, relative distance, reported pilot identity, NPC and targeting/attack fields. They did not establish full-system presence, all player movements, or a universal hostility classification.
- No hostility classification is inferred from a non-NPC flag, an unknown IFF value, or merely being near the ship.
- A newly visible pilot is **not** proof that a player entered the star system. A player may have moved into visibility or range; a missing row is not proof of departure.
- The confirmed threat alert needs a stable contact identity; unidentified rows are still shown and counted but cannot be compared reliably.
- The monitor is polling, not real-time or guaranteed protection. It does not change your sensor range and does not guarantee visibility of threats. A minimized or backgrounded browser can throttle the interval. The popup is not guaranteed always-on-top.
- No blockchain feed is connected in this build. A current, documented event schema and an authoritative mapping of gate IDs to systems must be validated first. Public programmable gate events, if available and verified, would be a distinct source of recorded gate activity, not a complete roster of every player or proof of current presence.

## Verification
- Personal edition: 314 JavaScript tests passed; 143 Python tests passed.
- Live alpha: 312 JavaScript tests passed; 134 Python tests passed, 9 legacy mock-related tests skipped.
- New scanner tests cover parser, exact large IDs, malformed or partial data, scope changes, no duplicate alerts, rate limiting, authorization, modal/popup UI logic, and session changes. Both of the owner's previous local snapshot exports parsed successfully (15/17 and 10/10 ships had exact-ID matched overview bearings); no private exports are included in the ZIP.
- Browser rendering and native Windows checks are pending: local Chromium binary unavailable in this environment; DOM-level tests passed, not an actual browser run. The EVE Frontier game itself and desktop notification delivery have not been exercised here.

## Next milestone: verified arrival intelligence
- Validate current official Ghost Protocol event metadata and any documented read-only event for system entries.
- Verify current official world/chain endpoint, package and event schema, gate-to-system mapping, and event completeness.
- If supported, add a separate verified gate-activity feed with provenance, timestamps and a distinction between a recorded gate traversal and current contact visibility.
- Test with two consenting players using the live game; confirm local contacts, attack/hostility flags, entry events where available, Windows notifications and recovery. Then resume private alpha release acceptance.
