# For Jiya

A WebGL lily bouquet with a six-second opening animation: growing stems, unfolding petals, and fine strands that settle into gentle motion.

- Move the pointer to tilt the bouquet.
- Click **Replay opening** or press **R** to replay.
- Click **Pause** or press **Space** to pause or resume.
- Reduced-motion preferences show the bouquet fully open and still.

## Deploy on Vercel

Import `TANMaYtO/For-Jiya`, keep the root directory at the repository root, and deploy. The included `vercel.json` selects **Other**, skips the build step, and serves the root directory. No dependencies or environment variables are required.

## Run locally

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>. The animation is contained in `index.html`.

## Credit

Based on [Kenzamn/lily](https://github.com/Kenzamn/lily). Original repository history is preserved, with an opening sequence, playback controls, and reduced-motion support added here.
