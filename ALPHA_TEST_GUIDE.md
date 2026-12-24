# FRONTEX v0.22.0 — Private live alpha

FRONTEX is an independent local companion for EVE Frontier: star charts, exploration logs, read-only game observations, crafting/inventory planning, fitting, flight simulation, logistics and backup. This is a **private testing build**, not a stable public release.

## For testers: first launch

**Requirements:** Windows, a functioning EVE Frontier installation with its official Ghost Protocol executable, Python 3.10 or newer (from the official Python Windows installer), and a current browser. Microsoft Edge enables the optional app-style window. This ZIP is not a self-contained installer or signed EXE; no administrator access or third-party Python dependencies are required.

1. Extract the entire **FRONTEX_v0.21.0_Live_Alpha_Windows.zip** to a writable folder. Do not start it from inside the ZIP. Do not copy another pilot's bridge configuration.
2. Start EVE Frontier and sign in as your own character.
3. Run `CHECK_INSTALL.cmd` first. On a new installation, missing configuration is expected; the install check does not connect to the game.
4. Run `FRONTEX_SETUP.cmd` for guided detection, authorization, verification and launch. The legacy `PAIR_READ_ONLY.cmd` remains available. FRONTEX automatically locates Ghost Protocol, prioritizing a running process or nearby game installation. Press Enter to confirm the official installation (or choose a different candidate). Enter your exact in-game character name. If detection fails, run DETECT_GHOST_PROTOCOL.cmd or enter the path manually. See GHOST_DETECTION_GUIDE.md. Review the in-game permission prompt. Approve only the **observe** scope for **FRONTEX Alpha**, not ship control or other action permissions. If the client rejects pairing, do not bypass it; send feedback with the error description instead.
5. Choose **START_ALPHA_APP.cmd** for an Edge app-style window, or **START_ALPHA_BROWSER.cmd** for your normal default browser. If Edge is not available, the app-window launcher opens the default browser. The connector terminal must remain open. You can also re-open the browser with `OPEN_IN_BROWSER.cmd` while the connector is running, or enter **http://127.0.0.1:8770/** in your browser.
6. Use **Check connection** then **Update scan**. Check connection now verifies the current system with a read-only observation; Update scan saves discoveries. Start with manual reads. Test Auto scan or Auto local only when you choose to enable them.
7. Open **Help & feedback** anytime. Follow the checklist and tick only tasks you actually tried.

Do not use port 8765 for this alpha. It is reserved for the personal build. Live alpha has its own browser origin, its own pairing identity and configuration file. It does not include a mock-mode launcher; mock connector requests are disabled. The alpha reads game data directly through the same validated, observe-only bridge used by the personal build. There is no remote game relay, multiplayer service, automatic data sharing, unattended flight, production job start or inventory mutation.

## Testing checklist

- Connect and run a manual update. Verify the current game system and whether new known/visited systems appear correctly.
- Search the atlas, try the distance and gate-network layouts; calculate a route through known gates. Schematics are not spatial coordinates; unknown systems/paths are not invented.
- Refresh local system; filter signatures, contacts and archive; check stale and unknown indicators.
- Review the discovery journal; add a scouting note and delete only that test note.
- In Crafting & inventory, use manual planning or the available read-only cargo/facility/recipe observations. Verify quantities and source confidence. Production preview predicts, never starts jobs.
- Create a logistics plan and save/reopen it, including collection and delivery stops, manual fuel/cargo assumptions.
- Refresh ship observations and create a fitting plan. Confirm the flight planner simulator is fictional, not an actual ship controller.
- Export a complete workspace backup. Preview the same file and check counts; cancel first. If you elect to restore, save the checkpoint and review all conflicts. Never reset real records for testing.
- Test resize, compact sidebar, keyboard focus, contrast, clarity, and reopen after restarting. Check that feedback checkmarks persist in the same browser profile.
- Report errors or unexpected behavior. Pause monitoring if a read repeatedly fails.

## Send feedback

From the header, click **Help & feedback**. Select the affected area, impact and optional usability rating. Describe steps, expected result, actual result and improvement ideas. Download the private JSON report and send it directly to the person who invited you through your agreed communication channel. No report is uploaded automatically. Do not enter real pilot names, URLs with tokens, system coordinates, game logs containing private data, or pairing credentials. Screenshots can be separately attached after redacting private information.

A support report from Settings → Connection & diagnostics may help. It is separate from feedback; review before sharing. Never send your full workspace backup or bridge configuration to other testers. All discoveries and plans remain local unless you deliberately export and share them.

## For the owner

Share only the **Live Alpha Windows ZIP** and this guide with testers. Your personal build remains on 8765, and alpha testing on 8770 will not overwrite your existing personal browser records. Use the same browser profile within each edition. An explicit export/import can migrate matching live data if you personally choose; nothing is migrated automatically. Distribute alpha privately, collect feedback JSON via the chosen channel, group by severity and reproduction steps, and address blockers before wider testing.

## Known limits

- Windows and the actual live game must be tested by the owner and invitees. Local automated tests exercise the connector and UI models with fixtures; no real pilot was paired or controlled during development.
- No cloud-hosted standalone edition: the normal browser still requires the local Windows connector, which is bound to localhost. Avoid exposing the port publicly.
- Only observed or manually entered data is displayed. Real recipe/inventory read support depends on the game's advertised observation contracts and permissions.
- This is an unsigned ZIP containing Python and browser assets; install Python yourself if missing. Check install before running; do not disable security tools.
- Backups exclude unsaved plans and live snapshots; no automatic cloud backup. The alpha is not yet production-ready.
