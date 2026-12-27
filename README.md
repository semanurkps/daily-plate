# Daily Plate

A lightweight personal nutrition tracker. Static frontend, local IndexedDB storage (Dexie.js), no backend, login, or cloud sync.

## Run locally

Open `index.html` in a modern browser. The app loads Dexie.js from a CDN, so an internet connection is needed on first load. Alternatively run `python -m http.server 8000` in this directory and open http://localhost:8000.

## Features

- Daily calorie, protein, carbohydrate, fat, and fibre tracking.
- Editable daily targets (defaults: 1,900 kcal, 140 g protein, 190 g carbs, 65 g fat, 32 g fibre).
- Monday–Sunday weekly totals; weeks reset independently, with no calorie carry-over or compensation.
- Add, edit, and delete food log entries.
- Recipe library with per-serving nutrition and quick logging.
- JSON backup/restore and CSV food-log export.

## Privacy and data

Food entries and recipes stay in IndexedDB in the browser/device where you use the app. There is no server-side database or account, and browsers/devices do not sync. Export backups regularly before clearing browser data or switching devices.

Nutrition values are entered manually; there is no food database or automatic nutrition estimation yet.

## Next iterations

Ingredient-level recipe calculations, weekly menu and shopping-list planning, and monthly check-ins can be added incrementally while keeping the app local-first and lightweight.
