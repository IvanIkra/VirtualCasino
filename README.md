# VirtualCasino: static version for GitHub Pages

This branch (`gh-pages`) holds only the GitHub Pages site. The original Flask project is on `main`.

There is no server here: the game logic runs in the browser, and users, balances, transaction
history and game settings are kept in `localStorage`. Every visitor has their own data, which is not
synced between browsers or devices.

Demo admin: `admin` / `admin`.

## Publishing

Settings → Pages → Build and deployment → Source: **Deploy from a branch**,
branch **gh-pages**, folder **/ (root)**.

## Run locally

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Layout

```
index.html, login.html, register.html, profile.html  — main pages
slots.html, roulette.html, crash.html, mines.html     — games
admin*.html                                            — admin panel
js/store.js   — storage (users, balance, transactions, settings)
js/layout.js  — navbar, ad-video deposits, access checks
css/style.css — styles
ad/           — ad videos
```

The 3D scene in the Crash game ("Падение хлеба", a falling loaf of bread) uses Three.js, loaded from the jsDelivr CDN.
