# FRONTEX v0.24.6 — Stability update

- Opening the D-scan Desktop alerts menu now reads the local connector status, not the game. Alert controls reflect an already enabled or disabled notification service in another window.
- A stale scanner cannot send a manual test or notification to a replacement connector session. Old contacts and alert history are cleared and monitoring stops until restarted.
- Failed Windows tray message submission clears the queued notification so the next attempt can recover. Explorer tray re-registration failure marks the icon unavailable.
- Launcher notification-settings shortcut displays a friendly fallback if Windows cannot open Settings.
- Keep the existing MUD UI, read-only scope, dual launch modes, profile origins and saved record formats. No new game command or mock alpha runtime.

## Automated regression
Personal: 316 JS + 144 Python. Live alpha: 314 JS + 135 Python. Total **909 passed**, 0 failures, 9 intentional legacy mock skips. Real Windows and game validation still required.

## Acceptance
- Start standalone D-scan from launcher in Windows app and browser modes.
- Open Desktop alerts in both windows and confirm the shared enabled/disabled status after reopening the menu. Click Test alert and check an actual Windows notification.
- Disconnect and reconnect with a different profile/session; old scanner records should clear upon the next connection check and monitoring must be restarted.
- Test game exit/restart, full app, profile isolation and backup restore.
- Next milestone: v0.25.0 industry improvements after the stability acceptance checks. Keep GitHub private until public alpha clearance.
