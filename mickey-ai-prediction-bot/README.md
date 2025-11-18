# Mickey Smart AI Prediction Bot (v7)

- Theme: Rich Black / Neon Blue (AI Tech)
- Icon: Prediction Dice Cube
- Tagline: “Mickey Smart AI Prediction Bot”

This repo publishes a landing page (**index.html**) and the app (**app.html**). Use GitHub Pages with root folder.

## Quick Deploy
1. Create a new **public** GitHub repo (e.g., `mickey-smart-ai-prediction-bot`).
2. Upload everything in this zip to the repo root (**index.html**, **app.html**, **assets/**, **favicon.png**, **.nojekyll**, **README.md**).
3. Settings → Pages → Source: **Deploy from a branch**; **Branch: main**; **Folder: /(root)** → **Save**.
4. Open the published URL → click **Launch App**.

## Using the App
- Paste your **Deriv API token (Trade permission)** → **Connect**.
- Choose **Symbol**, **Duration (1-5 ticks)**, **Stake** (min $0.35), **Execution** (Paper/Live/Mirror).
- Analyzer uses **last 5 digits** to produce an EVEN/ODD recommendation and confidence.
- Enable **Auto Trade** and set **Threshold** (default 75%). Auto places trades when confidence ≥ threshold.
- Live trades refresh your **real API balance** after each fill.

## Notes
- Default app_id is `1089`. Change it if you have your own app id.
- Session cap = **10 trades** (use **Reset Session** to clear).

Enjoy! 🚀
