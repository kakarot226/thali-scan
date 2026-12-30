# Thali Scan

A small phone web app that estimates calories and macros from a photo of an Indian meal.

- Uses the Google Gemini API. Each user enters their own API key in the app's Settings; it is stored only in that device's browser. No keys are kept in this repository.
- Meals are stored only on the device. A weekly export copies or shares them as a Markdown note and a CSV.
- Gemini gives weights and values per 100 g; the app does the arithmetic and flags numbers that do not add up.
- Single-page app: `index.html`, with `sw.js` and `manifest.webmanifest` for offline use and home-screen install.
