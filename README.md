# Mehdi & Sughra · Nikah & Valima Invitation

The Nikah & Valima edition of the wedding invitation, for guests invited to those two celebrations. It's a maroon version of the full invite, without the Mehendi or the countdown.

**Live:** https://hizaidii.github.io/nikah-valima/

## Editing

Everything you'd normally change lives in the `WEDDING` settings block near the bottom of [`index.html`](index.html): names, parents, events, the RSVP deadline and WhatsApp number, the closing message and the music file.

The link preview text shown in WhatsApp/iMessage is in the `<meta property="og:…">` tags at the top of the file. Those have to be edited by hand.

### Link preview image

`preview.jpg` (1200×630) is rendered from [`tools/preview-card.html`](tools/preview-card.html). If the names or dates change, edit that file, then re-render it with Chrome while the local preview server below is running:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --window-size=1200,630 --force-device-scale-factor=2 --virtual-time-budget=8000 --screenshot=card@2x.png http://127.0.0.1:8643/tools/preview-card.html
```

```bash
sips -z 630 1200 -s format jpeg -s formatOptions 82 card@2x.png --out preview.jpg && rm card@2x.png
```

## Preview locally

```bash
python3 -m http.server 8643 --bind 127.0.0.1
```

Then open http://127.0.0.1:8643/.

## Publishing

GitHub Pages serves the `main` branch from the repository root. Push to `main` and the live link updates within a minute or two.

## Credits

Background music: "Blessed Union" (Islamic wedding instrumental) by Invani Ataya, released as no-copyright music.
