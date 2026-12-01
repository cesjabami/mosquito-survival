# Mosquito Survival (app wrapper)

The game has an INSTALL button in its Settings (gear icon) and on the menu. It works through this page: put your page link in `APP_URL` at the top of `Code.gs`.

This repo is the installable "app shell" for the MAPECON game. The game itself and the leaderboard Sheet
run on Google Apps Script; this page opens it full screen and adds the app icon, name and install support.

## Publish
1. Repo Settings > Pages > Source: "Deploy from a branch" > Branch: main, folder: / (root) > Save.
2. Open https://YOUR-USERNAME.github.io/YOUR-REPO/ (the link appears on the Pages screen after about a minute).

## Change the game link
Edit `GAME_URL` near the bottom of `index.html` if you ever create a new Apps Script deployment.
(Deploy > Manage deployments > Edit > New version keeps the same link, so normally nothing to change.)

## Swap the icon
Replace the files in /icons (keep the same names and sizes) and favicon.ico. Bump `CACHE` in sw.js (ff-shell-v2).
