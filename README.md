# Gin scorebook

A Gin Rummy score tracker for 2–4 players, in a single `index.html` with no build step.

- Player profiles with career stats, fun facts, head-to-head records and table records
- Hands scored automatically: knock, gin, big gin, undercut and draw, with sit-outs for 3–4 players
- Dealer rotation, a target score you choose, and box, game and shutout bonuses at the end
- Score-race charts and a full game history

## Where scores are kept

Scores are saved in the browser's local storage on the device you play on. Use **Players → Backup** to export a `.json` file and import it on another device.

## Run it

Open `index.html` in a browser, or serve the folder with any static host. It is published with GitHub Pages from the `main` branch.
