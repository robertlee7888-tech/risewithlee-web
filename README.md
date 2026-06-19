# RiseWithLee

The website for **RiseWithLee** — a weekly motivational podcast on discipline, mindset, perseverance, and faith. One idea, three true stories, about twenty honest minutes.

🌐 **Live site:** https://robertlee7888-tech.github.io/risewithlee-web/
🎧 **Listen on Spotify:** https://open.spotify.com/show/09u8YEx6YZw2sj0Xzril9f

## About this repo

A single-page, static website built with plain HTML, CSS, and vanilla JavaScript — no build step, no dependencies. Everything lives in [`index.html`](index.html).

Highlights:

- **"Forge at Dawn"** visual theme with an animated hero, the signature "Standard Line," and a scroll-revealed "Super6" standards section.
- **Episodes grid** that pulls live cover art and titles from Spotify (via oEmbed), with a forged-gradient fallback when offline.
- **Mobile-first and accessible** — responsive layout, keyboard focus styles, skip link, ARIA labels, and `prefers-reduced-motion` support.

## Editing

### Add or change episodes

Episodes are driven by a single array near the bottom of `index.html`. Find the `EPISODES` list and edit only that — titles, cover art, and links update everywhere automatically:

```js
var EPISODES = [
  { id: '4U0LffgsZgOA3MjVRvPw0h', title: 'Who Has the Most Control of Your Life? Take Your Power Back' },
  // ...
];
```

Paste the episode ID from any Spotify share URL:
`https://open.spotify.com/episode/<ID>?si=...` → use `<ID>`.

## Deploying

The site is published with **GitHub Pages** from the `main` branch (root folder). Any push to `main` triggers an automatic rebuild:

```bash
git add index.html
git commit -m "Update episodes"
git push
```

Changes go live at the URL above within a minute or two.
