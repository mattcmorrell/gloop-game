# Gloop

A squishy slime pet game for kids. No ads, no purchases, no accounts.

Poke, stretch and tickle the slime, dye it, turn a photo into slime, feed it, bathe it, put it to bed, dress it in hats and animal costumes, and play five mini-games (Bubble Pop, Slime Merge, Merry-Go-Round, Funny Faces, Eat It). Caring and playing earn stars along a reward path and coins for snacks.

## Files

- `index.html` is the whole game: markup, styles and script in one file, no build step and no dependencies.
- `manifest.webmanifest`, `sw.js` and `icons/` make it installable on a home screen and playable offline.

## Run it locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Offline support only switches on when the game is served over HTTPS.

## Deploy

It is a static site: point any static host (Netlify, Cloudflare Pages, GitHub Pages) at the repository root, with no build command. On the iPad, open the site in Safari and choose Share, then Add to Home Screen.

When `index.html` or an icon changes, bump the `CACHE` name in `sw.js` so installed copies pick up the new version promptly.

## Saved data

Progress (color, name, coins, unlocks, the photo slime) is stored in the browser on that device only. Nothing is uploaded.
