# FRONTEX v0.24.6 — Detachable D-scan monitor

Double-click **FRONTEX.exe** after extracting the complete ZIP. See LAUNCHER_GUIDE.md for profile management, live game authorization and app/browser launch. Requires Windows x64 and Python 3.10+ with Tkinter. No terminal needed for normal use.

Retained cinematic layout: supplied mining background, secondary EVE Frontier mark, generic helmet avatar with six accent presets, compact profile selector and connection card. Existing one-click verified connect and launch, optional notification-area minimize, FX shortcuts and edition-specific profile backup/recovery remain. No game reads occur just by displaying the background. Browser workspace backups remain separate.

## v0.24.6 — Stability update
- Fixed shared alert settings refresh, stale-session alert protection, native tray queue recovery, and Windows settings fallback. See RELEASE_ACCEPTANCE.md for tests and remaining Windows checks.

## v0.24.5 — Standalone D-scan launcher
- Choose Windows app or Browser, then Connect & launch D-scan only. Opens the dedicated scanner window directly without loading the atlas.
- The full FRONTEX app and scanner use one verified local connector for the selected profile. Open either while connected; disconnect before switching profiles. No additional setup, game permissions or storage migration.
- Start monitor explicitly in the scanner. A same-browser Web Lock prevents simultaneous continuous scanning where supported; use only one monitor per profile. The existing global connector read lock and rate limit remain.

## Tutorial and D-scan refinement
- Eight-step launcher guide, 58 main guided checkpoints and a dedicated detached scanner guide.
- Compact rectangular MUD layout, grouped notification controls and collapsible alert history.
- Fixed stop/restart and stale session/selection handling, alert re-baselining, and missing distance fallback from exact matched bearings.

## Native Windows alerts
- Native FRONTEX notification-area alerts replace browser permission requests. Enable, Test alert, Disable and Windows settings are available from D-scan. No elevation or Windows policy modification. Delivery must be confirmed on Windows.
- Final automated regression: see RELEASE_ACCEPTANCE.md.

## D-scan
- New passive PVP/PVE D-scan map with CLOSE/FAR, wheel zoom, actual range rings, environment layer controls for rocks/structures/gates/wrecks, exact-ID matched bearings, NPC/player/threat markers, and the existing detached window. Other-ship combat is not reported by the verified schema. See DSCAN_GUIDE.md.
- No blockchain feed or confirmed system-entry alerts yet. Live Windows validation pending.
- Fresh game verification from v0.23.4 retained; improved detection invalidation and launcher startup error handling.
- Strict connector request validation and exact decimal logistics comparisons.
- Owner acceptance pending; this is not a public release. See STABILIZATION_CHECKLIST.md before any player distribution.
- Existing profile origins, browser storage formats, and launcher artwork retained.

## Previous release notes

# FRONTEX v0.22.0 — Private live alpha

Read ALPHA_TEST_GUIDE.md and README_FIRST.txt. Live observation only; no mock mode or real ship controls. The Windows launcher uses Python 3.10+ and opens an app-style Edge window or your default browser. Local origin: http://127.0.0.1:8770/.

Ghost Protocol is detected automatically during pairing. See GHOST_DETECTION_GUIDE.md for details and manual fallback.

## Release information
See [stability changelog](CHANGELOG_v0.24.6.md), [release checklist](RELEASE_CHECKLIST.md) and [publishing notes](PUBLISHING.md). No source license has been selected. Unofficial companion.
