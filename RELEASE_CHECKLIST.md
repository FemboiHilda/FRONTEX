# FRONTEX — release readiness checklist
**v0.24.6 Live Alpha | December 23, 2026**

This audit distinguishes implementation from actual live game verification. Freeze new features until the acceptance checks below are complete.

## 1. What we have

[x] = present in the alpha source; automated coverage is not proof of a live Windows/game pass.

| Area | Implemented | Status / boundary |
|---|---|---|
| Windows launcher | FX icon and artwork, character-bound local profiles, create/edit profile, avatar presets, detection, connection verification, tray and app/browser launch | Earlier owner screenshots confirm launch and live reads; latest build needs clean Windows acceptance. Unsigned EXE bootstrap, not a self-contained installer. Python 3.10+ with Tkinter required. |
| Ghost Protocol | Automatic detection of running installation, manual path fallback, observation-only pairing, cooldown guidance, errors and connection recovery | Earlier pairing and scan confirmed. No game password collected; no gameplay commands. |
| Star chart / system registry | Known and visited systems, search, zoom, fit, route planning with waypoints, gate evidence and risk filters | Earlier real scan: 58 known systems, one visited, four gate links; chart uses schematic coordinates, not verified exact positions. |
| Local system | Object directory, map, nearby radar, visibility and hostility evidence, auto local, snapshots and discovery archive | Earlier local read: 141 objects, 27 visible contacts, 5 signatures. Stale/unknown data correctly distinguished in design; repeat live. |
| Exploration | Discovery log, notes, resource index and filters, imported observations | Local history, not a live player-tracking record. |
| Industry | Item and recipe records, stock by location, build requirements, shortages, projects, planning queue, gathering sources | Manual records supported; optional observed inventory/recipe or production-preview reads depend on game contracts and permission. Live completeness unverified; no orders started. |
| Logistics | Route and cargo planning, inventory allocation estimates and saved plans | Planning only, no actual cargo movement. |
| Ship manager | Ship state, statistics, hull sections, fitted modules, fitting/readiness planning | Earlier four observation sources returned; cargo remains conditional/manual where unsupported. |
| Flight planner | Manual checklist, simulated fuel/time/cargo, dry-run task queue, stop/pause and fault injection | Earlier example completed 4/4 steps, 87/100 simulated fuel, 115 s. Not real autopilot. |
| D-scan | Separate launcher entry and detachable in-app monitor, close/far/fit and zoom, ship/contact directory, environment layers, distance/type filters, labels, alert history | Passive client-visible observations, not game-triggered scan. Positions require a reported bearing. Red means reported hostility/attack on own ship; newly visible named pilot is not system-entry proof. |
| Windows alerts | Native notification enable/disable/test/settings, no browser permission or admin elevation | Automated shell fixture tests; actual Windows notification delivery still open. |
| Storage | Local profile/workspace storage, backup, validated import/merge, export, recovery, diagnostics | No cloud sync. Browser/profile origins matter; test backup restore. |
| Onboarding | Launcher guide, 58 main pointer tutorial checkpoints, detached D-scan guide, connection guide and feedback export | Latest pointer placement and small-window behavior need live UI checks. |
| Release engineering | Live-only alpha archive, source/tests, documentation, Git ignore and bug report template | No runtime mock mode in distributed alpha. Test fixtures remain in source only. No GitHub release published yet. |

## 2. Automated verification

- [x] Previous full regression: 909 passes, 0 failures, 9 intentional skips (legacy mock tests excluded from live alpha).
- [x] Personal: 316 JS + 144 Python passed. Alpha: 314 JS + 135 Python passed.
- [x] Fresh extracted GitHub source tested independently: 314 JS passed; Python 144 collected, 135 passed and 9 skipped.
- [x] Alpha runtime/source separation; verify launch asset manifest and local routes.
- [ ] Real Windows/game acceptance. Fixtures, source tests and package integrity are not real game authorization or GUI validation.

## 3. Owner acceptance (blockers for shared alpha)

### Setup and launcher
- [ ] Clean Windows x64 account: extract ZIP and install supported Python/Tkinter if absent. No terminal required for normal launch; keep Windows security enabled.
- [ ] Confirm FX EXE icon, launch, resizing, DPI, minimum window size, connection card, tray restore and clean exit.
- [ ] Verify automatic Ghost Protocol detection on non-default drive; manual browse if unavailable.
- [ ] Test approved observe-only pairing, denied/expired prompt, cooldown, offline game, restart and recovery. No retry flood.
- [ ] Create two local profiles, rename and switch after disconnect; ensure records/character selection stay isolated.
- [ ] Windows app and default browser open correctly. Standalone D-scan from a disconnected launcher does not load atlas; full app from same connected launcher reuses verified connector.

### Maps and game reads
- [ ] Refresh scan; verify current system and data age; confirm repeat scan merges rather than duplicates.
- [ ] When ship is powered and safe to travel, manually traverse a gate, confirm new system and auto scan; verify route evidence and filters.
- [ ] Refresh local map/radar; toggle auto local; confirm stale state, unknown hostility, directory filters and archive persistence.
- [ ] Check registry, discovery log and notes/resource journal; test search, pagination and add/edit/cancel.
- [ ] Validate real ship snapshots, fitting, readiness, missing fields and optional cargo/recipe reads when supported.
- [ ] Build a small manual example from item → recipe → inventory → shortage → project → logistics; export/import; compare expected quantities.
- [ ] Flight dry run: complete, pause, reset, fault and stop; verify no actual movement or production.

### D-scan and notifications
- [ ] Start/stop/restart repeatedly, detach, resize and close; confirm no double polling within a supported browser profile, and shared connector lock handles contention.
- [ ] Close/far/fit, wheel zoom, range/type filters, layers, marker selection, labels and contact directory remain consistent.
- [ ] Observe friendly/unknown contacts and NPCs with a cooperating tester. Verify red only on evidence; no false player-entry, third-party-combat or off-sensor location claims.
- [ ] Test native alert while window focused and minimized; enable, test, disable and re-enable. Confirm OS notification is actually displayed, not merely accepted by shell.
- [ ] Stop monitor/disconnect, ensure no continuing alerts; verify stale/disconnected state after game restart.
- [ ] Review guided pointers for launcher, full app and independent scanner in small and maximized windows.

### Data and feedback
- [ ] Back up a disposable test workspace; restore/import, validate counts, restart and confirm persistence. Never reset real records to test.
- [ ] Feedback form/export and diagnostics work. Redact pilot names, tokens, private paths and screenshots before sharing.
- [ ] Second tester performs clean install, fresh pairing and both launcher modes without owner assistance.
- [ ] No open critical bugs: crashes, wrong character, data loss, permission escalation, repeated connector failure, fake threat data or leaking user data. Rebuild and re-run tests if fixed.

## 4. GitHub and sharing checklist

- [x] Live-only source staging; Windows alpha ZIP exists separately.
- [x] README, setup/tutorial/notification docs, known limitations, issue template and ignore rules.
- [x] SHA-256 for current Windows package; compare before publishing.
- [ ] Create private repository FRONTEX under owner's account. Source first, not personal edition or backups. Keep private until assets are cleared.
- [ ] Confirm right to redistribute supplied game logo and background; otherwise replace with permitted/original artwork and rebuild. Check current game developer rules for companion integrations.
- [ ] Owner decides source license. No open-source license is assumed or included.
- [ ] Complete Windows acceptance and record tester results; resolve release blockers.
- [ ] Draft release: tag v0.24.6-alpha, title FRONTEX v0.24.6 — Live Alpha, mark pre-release; attach only Live Alpha Windows ZIP and checksum.
- [ ] Review release text, download link, install steps and feedback instructions; invite a small group first. Public repository/release only after rights, license and acceptance decisions.
- [ ] Collect feedback, triage issues and release patches; do not publish user profiles, logs, pairing files or workspace backups.

## 5. Not included yet / roadmap after alpha

1. Stabilization patches and tester feedback; UI/launcher polish and compatibility.
2. Self-contained, signed Windows installer, upgrade/rollback and desktop shortcut onboarding (current EXE depends on installed Python).
3. Verified live inventory/recipe/production observation coverage and provenance, without guessing unsupported fields.
4. Optional shared or blockchain event integration only after documented availability and game authorization; no assumption of global pilot positions, exact player entry or third-party combat.
5. Evaluate officially permitted pilot task capability; real AFK autopilot is not implemented and no ship is controlled by this alpha.
6. Beta milestone after successful clean installs and regression, then release candidate. No new feature work before the initial alpha acceptance.

## 6. Test record

| Test | Version | Tester / date | Outcome | Reproduction / issue |
|---|---|---|---|---|
| Fresh Windows install | 0.24.6 | | Pending | |
| Full app Windows / browser | 0.24.6 | | Pending | |
| Standalone D-scan both modes | 0.24.6 | | Pending | |
| Native desktop notification | 0.24.6 | | Pending | |
| Real gate transition | 0.24.6 | | Pending | |
| Backup and profile isolation | 0.24.6 | | Pending | |
| External tester acceptance | 0.24.6 | | Pending | |

**Release status: ready for private source staging; not yet verified for public distribution.**
