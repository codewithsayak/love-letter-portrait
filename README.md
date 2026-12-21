# Love Letter Portrait

A portrait made only of words — "I love you" in 12 languages. Each word takes the
brightness of the photo under it, so the picture appears in black & white. Move
your pointer over the portrait and the words under it bloom into colour and float.

Made by @codewithsayak.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Features

- 📷 **Choose a photo** — it is redrawn as words, entirely in your browser (nothing is uploaded).
- 🖌 **Colour brush** — move your mouse or drag a finger; words under the pointer turn colour and float.
- 📱 **Responsive layout** — controls and portrait resize to fit phones, tablets, and desktop screens, including safe areas and orientation changes.
- 🔀 **Shuffle** — re-randomise the words.
- **Aa Text size** — smaller means more detail.
- **Colour mode** — always show colour instead of black & white.
- **Save PNG** — downloads a 2× resolution copy of the portrait.

A demo heart is shown on load so you can see the effect before choosing a photo.

## Customise

Edit the `WORDS` array in `index.html` to use your own phrases, or tweak the
constants at the top of the script (`FONT_PX`, `HOVER`).

## License

MIT — see [LICENSE](LICENSE).
