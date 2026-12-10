# FitCompass v4

A static, iPhone-friendly fitness and nutrition tracker. Data is stored locally in the browser on this device.

## Update an existing GitHub Pages installation
1. Download and extract `FitCompass_iPhone_App_v4.zip`.
2. In your existing `fitcompass` GitHub repository, replace `index.html`, `sw.js`, and `manifest.webmanifest` with the files from this folder (keep them at the repository root).
3. Commit the changes.
4. Open the same GitHub Pages URL in Safari. Refresh after the deployment completes. If the old version remains visible, close the app and reopen it after a minute; the service worker cache is versioned as v4.

Do not clear Safari website data or delete the app's local data while updating. Your profile and logs remain in the browser's local storage when you keep using the same website origin and browser context. Export your data periodically from Profile.

## v4 changes
- Expanded exercise library across squat/lunge, hinge/glute, chest, shoulder, back, arms, core, and accessory movements.
- Workout editing: swap one exercise for an alternative in the same movement slot, remove an exercise, or add another exercise without rebuilding the rest of the workout.
- Added a refreshed navy, teal, and warm-coral color palette.
- Preserves the existing `fitcompass_v1` local-storage key for existing profile and training data.

## Install on iPhone
Open the GitHub Pages URL in Safari → Share → Add to Home Screen.
