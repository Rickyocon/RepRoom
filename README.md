# RepRoom

A workout tracker that builds programs from the equipment you actually own, then tracks every set, rest timer, RPE and personal record.

- Equipment-aware program builder (2–6 day splits, strict "my equipment only" or hybrid with bodyweight)
- 295 exercises with animated how-to figures, plus your own custom exercises
- Templates, live workout logging with auto-fill, rest timers between sets, swipe to delete
- Sticky notes per exercise and per template
- History, PRs, strength charts, sets per muscle, body weight
- Works offline and installs to the Home Screen (iPhone: Safari → Share → Add to Home Screen)

## How it's built

A single-page web app: `index.html` (HTML, CSS and JavaScript, no build step), a web app manifest, a service worker (`sw.js`) for offline use, and icons.

Data is stored on the user's device in IndexedDB. Backups can be downloaded and restored from Settings. Cloud accounts and cross-device sync are planned.

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Hosted with GitHub Pages from the `main` branch (root folder). Any push to `main` updates the live site.

---

RepRoom is for general fitness tracking and is not medical advice.
