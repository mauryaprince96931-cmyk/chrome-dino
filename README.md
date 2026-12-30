# Chrome Dino — Hosted Playable Edition

Play online at **https://mauryaprince96931-cmyk.github.io/chrome-dino/**

This is an editable, browser-playable copy of Chrome's offline T-Rex Runner.

## Controls
- `↑` / `Space` / tap / click — jump (hold for higher jump)
- `↓` — duck on ground, fast-fall in air
- `Enter` — restart after crash
- `F` — arcade mode
- Double-click/tap **HI** score — reset high score

## Files you can edit
| What | File |
|---|---|
| Physics, speed, score, obstacles, controls | `resources/dino_game/*.js` |
| Sprite coordinates & hitboxes | `resources/dino_game/offline-sprite-definitions.js` |
| Sprite art (1× / 2×) | `images/default_100_percent/100-offline-sprite.png`, `images/default_200_percent/200-offline-sprite.png` |
| Sounds (base64 MP3) | `index.html` (`<audio>` elements) |
| Styling | `custom.css`, `trex.css` |
| Startup / sprite swapping | `script.js` |

`GAME_DATA.md` is the complete numeric reference for every tweakable value.
`chromium_source/` contains the original official Chromium TypeScript files,
sprite sheets, MP3 sounds, and offline error-page HTML/CSS/TS.

## Test locally
```sh
node serve.js
# open http://localhost:8080
```

## Publish your edits
```sh
git add .
git commit -m "your change"
git push
```
GitHub Pages serves `main` automatically (usually live within ~1 minute).
