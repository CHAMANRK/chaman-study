# Chaman Study (exam study planner) - HANDOFF
- Android APK: Capacitor 6 + plain HTML/JS (www/index.html, single file). Package com.chaman.studyplanner.
- CI: .github/workflows/build.yml on tag v*; `cap add android` runs in CI (android/ not committed). Signed with permanent keystore from GitHub Secrets: KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD. Never paste/hardcode keys.
- Version: const VERSION in index.html (CI reads it). Update check = GitHub latest release of repo set in Settings (public repo).
- Logic: pages per book are user-editable parts (no hardcoded). Daily target = ceil(remaining/studyDays)+1, studyDays = today..(exam - revision days) minus off days. Check-in at 00:00 notification logs pages for previous day (before 5am = yesterday); shortfall redistributes automatically.
- State in localStorage key sp_state. Notifications: @capacitor/local-notifications (00:00 check-in + slot reminders).
- v0.1 scope: setup, today plan, check-in, books progress (total/done/left only), settings, update check.
- Pending: device test of v0.1 (notification + check-in). Design system colours are placeholders (CSS vars in :root).
