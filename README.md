# FitCompass v8

A mobile-friendly fitness, activity and nutrition tracker designed for GitHub Pages and iPhone Home Screen use.

## What's new in v8
- Expanded affordable, high-protein meal inspiration for breakfast, lunch, dinner and snacks (40 ideas).
- Meal ideas can populate the food logger with estimated macros for review before saving.
- Food logging supports a selected date; the food history date picker lets you inspect, edit, delete and re-date meals from any day.
- Activity logging supports a selected date; the activity history date picker lets you inspect, edit, delete and re-date activities from any day.
- Weekly stars recalculate from dated food and strength logs when records are changed.
- Personalized home greeting uses the name saved in Profile; without a name it says “there” rather than “athlete.”
- New compass/outdoor-fitness app icon and refreshed navy, teal and gold visual style.

## Install/update
Upload the contents of this folder to the root of the existing GitHub Pages repository, replacing `index.html`, `sw.js`, and `manifest.webmanifest`, and adding `icon-192.png` and `icon-512.png`. Commit the changes, then reopen the existing Pages URL. On iPhone, if the app was already added to the Home Screen, close it fully and reopen it after the site updates. iOS may retain the old Home Screen icon until the web app is removed from the Home Screen and added again.

## Data
The app retains the `fitcompass_v1` localStorage key and existing record structure. Data remains local to the exact site origin and browser storage. Updating the app does not intentionally clear user data. Export a JSON backup periodically using Profile > Export my data.

## Notes
Meal and food macros are estimates; confirm portions and package labels. Meal suggestions are not medical or dietary advice. Activity calorie values are estimates rather than measurements.
