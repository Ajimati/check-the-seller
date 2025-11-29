# Marketplace Buyer Safety: static HTML page

Notes while building a static HTML page for second-hand marketplace buyers.

## Why this page

Profile photos on classifieds are often stolen. A quick check takes a minute.

## What I did

One `index.html` and a stylesheet. The widget snippets are pasted as-is. `tools/set-ref.mjs` swaps your referral code into every file in one go.

## Embed code used

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Run it

- [ ] Open `index.html` in a browser, or serve the folder with `python -m http.server`.
- [ ] Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

## Things I ran into

- The widget scripts load from faceseek.online, so the page needs internet access.
- A strict Content-Security-Policy has to allow `script-src https://www.faceseek.online`.

## Next

- Dark theme
- Cookie-free analytics snippet
- A second page with usage tips

## Related

Related Space on Hugging Face: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/. Handy for checking your expectations before you build anything.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT
