# Texture translator · Alien Signal II

Only in Tan Dinh can we see these textures. Only in Tan Dinh can we hear these sounds.

A web page that turns a texture photographed in Tan Dinh into a woven pattern, then plays that pattern as music made from field recordings around Tân Định market.

Alien Signal II · NTNU × RMIT · December 2026.
Recordings by Aly, Bảo Châu, Casper, Selene, Tina and the first field set.

## Files

- `index.html`: the whole page
- `s/`: 61 recordings (MP3) and `sounds.json`, which holds each recording's measurements
- `tex/`: 24 texture photos

## Publish on GitHub Pages

1. Create a new public repository on GitHub, for example `texture-translator`.
2. Upload everything in this folder (`index.html`, `README.md`, `.nojekyll`, and the `s` and `tex` folders) to the repository's main branch. You can drag the files onto the repository page.
3. In the repository, open **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, then branch `main` and folder `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/texture-translator/`.

The page has to be served from a web address: opening `index.html` directly from your computer will not load the sounds.
