# Thali Scan (v1.0)

Phone web app that scans a photo of an Indian meal and estimates calories, protein, carbs and fat against daily goals.

- **Owner:** HEALTH · **Runner:** Gaffer · **Builder:** BUILD · Workshop
- **Brief and run note:** vault `02_Areas/BUILD/BUILD · Workshop/Meal Scanner/`
- **AI:** Google Gemini API (free tier). The key is typed into the app's Settings and saved only on the phone. Never commit a key here.
- **Data:** stored in the phone's browser (localStorage) only. Weekly export as Markdown + CSV, shared into a Claude chat to file in the vault.

## Files
| File | What |
|---|---|
| `index.html` | The whole app (HTML, CSS, JS in one file) |
| `sw.js` | Service worker: lets the app open offline |
| `manifest.webmanifest`, `icon*` | Home-screen install |

## Deploy
Served by GitHub Pages from this repo's `main` branch (root). App URL: https://kakarot226.github.io/thali-scan/
