B767 LOG CHECK — Prototype v2

Files:
- index.html: app interface and calculation logic
- manifest.webmanifest: iPhone Home Screen app metadata
- sw.js: basic offline caching

VERSION 2:
- Tech Log number replaces flight number on new entries.
- Add takeoff/landing UTC times and calculate elapsed airborne duration.
- Use the elapsed duration as flight hours only if it matches approved procedure.
- Overnight flights are handled by treating earlier landing as next day.
- Existing IndexedDB entries are preserved; past flight numbers appear as legacy values.
- Update index.html and sw.js together in GitHub; manifest is unchanged.

IMPORTANT:
This prototype stores data locally in IndexedDB in the browser on one device.
It does NOT yet have company email authentication, shared multi-user sync,
central database, role-based permissions, central backup, or administrator
controls. CSV and JSON export/import are provided for manual transfer only.

To install on iPhone:
1. Host these files on an HTTPS website (the service worker requires HTTPS).
2. Open the website in Safari on the iPhone.
3. Tap Share > Add to Home Screen.
4. Launch B767 LOG CHECK from the Home Screen.

Before operational use:
- Validate calculations and workflows against approved company procedures.
- Confirm how flight time and cycles are defined and sourced.
- Implement secure company identity sign-in and a central database.
- Implement audit-controlled corrections, access roles, retention, and backups.
- Conduct engineering/quality/regulatory review. This is not an approved aircraft
  technical record and must not replace the approved Tech Log.
