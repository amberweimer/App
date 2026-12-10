# FitCompass v3

## Update an existing GitHub Pages deployment
Upload and replace `index.html`, `sw.js`, and `manifest.webmanifest` in the repository root, then commit. Keep the same repository and exact Pages URL to retain local browser storage.

## New in v3
- Save your name and see a personalized greeting on the home screen.
- Visible confirmation toast after saving profile, lifts, activities, food and weigh-ins.
- Exercise dropdown populated from suggested exercises and your own lift history.
- Select an exercise to prefill your last logged weight, reps and sets.
- Suggested workout cards display the last recorded performance and include a Use in lift log action.
- Attempts to recover existing FitCompass data from known older localStorage keys.

## Important data note
Local browser data is scoped to the exact origin (scheme + hostname + port) and browser profile. If the previous app was opened at a different GitHub Pages URL, from a different browser, or in a separate Home Screen web-app storage context, this build cannot read that separate storage automatically. Exported JSON backups can be used for recovery in a future import feature.
