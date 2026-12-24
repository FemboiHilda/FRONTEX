# FRONTEX v0.24.5 — Stabilization

## Start here

1. Download and extract the entire matching Windows ZIP into a writable local folder. The new x64 Windows executable, **FRONTEX.exe**, is at the top level and has the orange FX icon. Do not move the EXE away from its bundled bridge and dist folders.
2. Start EVE Frontier and sign in to your character in the game. If an older FRONTEX connector is running, close it first.
3. Double-click **FRONTEX.exe**. The branded FRONTEX Launcher has a profile selector along the bottom and connection controls on the right. No command prompt or terminal login is needed.
4. Choose **Existing workspace** to keep the previous edition's browser origin, or click **+ New profile** and enter a display name for a separate pilot/workspace.
5. Enter the exact in-game character name, choose **Windows app** or **Browser**, and click **Connect & launch FRONTEX** or **Connect & launch D-scan only**. A valid saved installation is preferred; the launcher verifies actual observation access before starting the connector. If it cannot connect, expand **Connection settings**. Use Detect or Browse if necessary. If authorization is required, click **Authorize in game**, switch to the game and review the observe-only prompt. No authorization request is sent automatically.
6. After successful authorization, click **Connect & launch FRONTEX** or **Connect & launch D-scan only**. You can also use **Verify only** under Connection settings to check access without launching. Keep the launcher running. The launcher hosts the local connector itself, not a separate terminal window. Either product button opens its own window on the existing connection.
7. In FRONTEX, click **Update scan**. Use **Guided tour** to follow the interactive pointer walkthrough. Actual game data comes from your game; the live alpha has no mock game mode.
8. When finished, stop automatic scanning, close the frontend and click **Disconnect** in the launcher. You can now select another profile. Closing the launcher ends its connector session. It refuses to disconnect while a game observation is still in progress.

## Profile management

These are local FRONTEX profiles, not new EVE accounts. No email, game password, API key or remote login is collected. Your character authorization is still controlled by EVE Frontier.

- **Existing workspace** reserves the legacy personal origin 127.0.0.1:8765 or alpha origin 127.0.0.1:8770. Existing records remain available if opening the same browser profile used previously. If the launcher detects a saved legacy configuration in the extracted folder, it can prefill its character and executable.
- Up to 32 additional profiles per edition use persistent separate loopback ports (personal 18700–18731, alpha 18800–18831). Browser origin isolation keeps atlas, industry, logistics, ship, flight, tutorial and feedback records separate. Profile display name can be renamed without changing that origin.
- Select profiles from the launcher; do not manually edit ports. Character changes to an existing profile require confirmation because that retains its previous records. For a separate character, prefer a new profile.
- Launcher profile settings are in %LOCALAPPDATA%/FRONTEX/Personal/profiles.json or %LOCALAPPDATA%/FRONTEX/Alpha/profiles.json. These are local settings, not atlas backups. Protect them and do not delete them: the stored port mapping identifies each workspace. Atlas data stays in the browser's profile storage.
- App window mode uses Microsoft Edge's app-style window and falls back to the default browser if unavailable. Edge and another browser may use different storage. Use the same browser/profile for existing records or manually export/import the full workspace. Profiles are not password-protected and are not intended as an access control boundary against other users of the same Windows account.
- No profile deletion is exposed yet; this avoids accidentally reusing a port containing existing records.

## New launcher controls

- The launcher uses the supplied mining scene as its background, an unobtrusive secondary transparent white EVE Frontier brand mark, and a responsive right-aligned launch card. The card scrolls only when its contents exceed the viewport. The Windows title bar and keyboard navigation remain.
- Click **+ New profile** or **Edit profile** to choose one of six avatar accent colors and a display name. Existing saved presets retain their color mapping. The generic helmet illustration is decorative and not the EVE character portrait.
- **Tools → Export profile backup** saves the mappings, names, avatar, launch mode and local connection settings. The export is private and does not include game credentials or browser atlas contents. Export the full workspace from FRONTEX Settings separately. Restore only into the matching edition. A conflict in identity or port is rejected rather than changing an existing origin.
- If the saved profile file cannot be read on startup, the launcher can ask to restore a previously saved matching-edition profile backup. The original unreadable file is preserved before replacement.
- **Tools → Create Desktop shortcut** or **Create Start Menu shortcut** creates a current-user FX shortcut to this extracted installation without elevation. If an older shortcut points somewhere else, remove or rename it yourself first. Keep the extracted files together.
- **Minimize to tray** keeps the launcher session running; click its FX notification-area icon to restore. If Windows cannot provide a tray icon, the launcher minimizes normally. Closing the launcher still ends the connector.

## If connection fails

- Confirm the game is running and the intended character is signed in.
- Use Detect or Browse if Ghost Protocol moved.
- Verify before re-authorizing. If the authorization prompt was refused or timed out, respect the three-minute cooldown. An indicator appears in the launcher; there are no repeated automatic authorization requests.
- If a port is in use, disconnect the old FRONTEX session. Do not change ports manually or disable security software.
- A successful verification reads the current system but does not merge atlas data. Update scan saves the discoveries separately.
- The existing command scripts are retained as advanced fallback/debug tools. They are not needed for normal use.

## Build and testing notes

The executable is a real unsigned PE32+ Windows x64 GUI launcher with embedded FX icon. It starts an installed windowed Python interpreter (or a hidden console interpreter fallback), and opens the included Tkinter launcher. It is not a self-contained installer: requires Python 3.10+ with Tkinter and a Windows browser. Install Python from its official site if the launcher reports it is missing. Windows SmartScreen may treat a new unsigned executable as untrusted; verify the supplied SHA-256 and source/build instructions before deciding whether to run it. Do not disable security protections.

The launcher uses a local HTTP connector on loopback only. It does not ask for ship-control permissions, execute ship actions, upload records, or synchronize tribe data.

Automated coverage: profile creation, persistence, unique names/IDs/ports, stable renaming, maximum profile count, legacy settings, loopback host restriction, per-edition port ranges, guided tour and existing module regression tests. The Windows GUI and actual in-game authorization/read are not runnable in the current Linux build environment, so the owner must verify on Windows before sending this build to testers.

## Cinematic build acceptance checklist

- [ ] Confirm original mining backdrop, both marks and the pilot portrait load without stretching.
- [ ] Resize the launcher, including its smallest size, and test the connection settings panel when expanded.
- [ ] Confirm detection alone shows an amber status, not a falsely verified green state.
- [ ] Confirm actual game access changes the status to verified; running session exposes Disconnect; disconnect restores the unverified state.
- [ ] Select and edit separate profiles and confirm their workspace port and browser data are preserved.
- [ ] Test both Windows app and browser launch modes.

## Windows acceptance checklist

- [ ] Confirm splash, cinematic dashboard and avatar accents on Windows.
- [ ] Test Connect & launch with an already authorized character.
- [ ] Test tray minimize/restore and both shortcut locations.
- [ ] Export a profile backup, restore only a known matching-edition backup and check existing records remain intact.

- [ ] Double-click FRONTEX.exe; FX shortcut icon, launcher and no command prompt.
- [ ] Existing workspace opens old atlas in the same browser profile/origin.
- [ ] Create second profile; verify and open a fresh atlas.
- [ ] Rename profile, disconnect, reopen; its data and selection remain.
- [ ] Auto-detect Ghost Protocol and verify existing authorization.
- [ ] Test first-time game authorization and cooldown.
- [ ] Disconnect when no active read and reconnect to the selected profile.
- [ ] Try app window and regular browser.
- [ ] Run full backup export and verify retained older records.
- [ ] Verify no mock mode in live alpha.

Next: verify the new detachable D-scan monitor in the real Windows game (see DSCAN_GUIDE.md), then evaluate documented on-chain gate evidence and clean-machine installer testing before GitHub alpha preparation.

### Updated launcher Guide
Click **Guide** in the launcher header for a eight-step pointer window explaining profiles, character link, Ghost Protocol detection, launch mode, Connect & launch, recovery and minimize to tray. The guide does not connect or authorize automatically.

### D-scan as a standalone application
Choose a profile and launch mode, then **Connect & launch D-scan only**. The launcher verifies actual observation access, starts the same local connector, and opens only the dedicated scanner page. Click **Start monitor** or **Read once** there. Closing the scanner stops its polling; keep the launcher running or disconnect explicitly. Return to the launcher to open the full app with the same connection. A supported browser prevents two continuous monitoring windows for the same local origin; different browsers may not share that lock. Use a single monitor per profile.
