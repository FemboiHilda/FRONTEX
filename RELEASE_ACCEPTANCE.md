# FRONTEX v0.24.6 — alpha release candidate

## Automated regression
| Edition | JavaScript pass | Python pass | Intentionally skipped |
| --- | ---: | ---: | ---: |
| Personal | 316 | 144 | 0 |
| Live alpha | 314 | 135 | 9 legacy mock-mode tests |

Total 909 pass, zero failures; 9 skipped. Tests exercise atlas, storage and backup, navigation, routes, discovery, local observation and radar, crafting, logistics, ship observations, flight simulation, onboarding, launcher and connector, D-scan and native notification lifecycle. Native notification tests substitute a shell fixture; they do not prove Windows delivery. The game is not installed in the build environment.

## v0.24.6 stability fixes
- Alert menu checks shared native notification state without game reads or a notification POST.
- A replaced connector session clears previous contacts and prevents manual alerts from being sent to the new profile.
- Failed Windows tray post clears its queued request; a failed tray re-registration marks the icon unavailable for recovery.
- Launcher Windows settings button handles an unavailable Settings URI.

## Owner acceptance before distribution
- [ ] Extract to fresh folder; keep the old version and back up existing workspace.
- [ ] FRONTEX.exe starts without a terminal. Confirm both Windows app and browser mode.
- [ ] Detect Ghost Protocol; authorize observation scope if needed; verify game connection.
- [ ] From disconnected profile, launch D-scan only in Windows app mode; confirm no atlas window loads. Disconnect, repeat in Browser mode. Open full FRONTEX from the connected launcher; verify profile origin and access are unchanged.
- [ ] Confirm same-browser duplicate continuous monitors are rejected, stop the first and start the second, and close scanner to release monitor lock.
- [ ] Open Launcher Guide, Guided tour → D-scan, and detached D-scan Guide; check pointer placement and small-window layout.
- [ ] D-scan → Desktop alerts → Enable Windows alerts → Test alert. Observe an actual Windows notification. If missing: Windows settings → enable Notifications, check Do not disturb, check notification sender permissions, retry after five seconds.
- [ ] Disable alerts; re-enable; test in detached window. Check notification area while minimized. Disconnect and confirm no new native alerts are sent.
- [ ] Confirm actual threat and newly visible pilot notifications using consensual live game testing. Never infer system entry from local visibility.
- [ ] Verify live scan, system change, route, auto scan/local, recovery after game exit and restart.
- [ ] Test second profile, browser backup and restore, crafting/logistics data, ship refresh and flight dry run.
- [ ] Install on clean Windows x64 test account with Python 3.10+ and Tkinter. Check unsigned executable behavior and help instructions.
- [ ] Review rights to redistribute the supplied game art/logo, or replace with permitted assets. Decide source license and repository visibility.
- [ ] Review tester feedback/privacy guidance; publish only live alpha, not personal or private backups.

No new gameplay feature is added; the scanner stays read-only. Existing MUD interface and launcher art are retained. Notification delivery depends on Windows shell policy and user preferences. No blockchain/system-entry feed or automation is claimed. Microsoft Defender/SmartScreen protections must remain enabled.
