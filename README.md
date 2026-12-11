# FitCompass v9

A personal training, activity, and nutrition tracker designed for iPhone Safari / Add to Home Screen.

## v9 updates
- Weekly success stars now require at least 300 estimated activity calories and food calories at or below 110% of the daily calorie target. There is no lower calorie threshold and strength logging is not required.
- Tap any weekday in the dashboard's Weekly wins row to see that date's food calories, macros, activities, activity calories, and strength entries.
- Meal ideas are now tucked into an expandable Browse meal ideas section instead of taking up the page by default.
- Removed the small app icon from the in-app header. The Home Screen icon remains available through the manifest and touch icon.
- Updated heading and greeting typography with a serif display font paired with the existing clean sans-serif body font.

## Install / update
Replace `index.html`, `sw.js`, and `manifest.webmanifest` in the root of your existing GitHub Pages folder. Keep `icon-192.png` and `icon-512.png` if you already use the v8 icon. Commit and reopen the same Pages URL.

## Data
The app continues to use the existing `fitcompass_v1` localStorage key. Do not clear Safari website data when updating. Export a backup regularly from Profile.
