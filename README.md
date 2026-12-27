<p align="center">
  <img src="docs/images/hero.png" alt="A YouTube feed where every thumbnail and channel avatar is a generative poster in one of five styles" width="100%">
</p>

<h1 align="center">Plakat</h1>

<p align="center">
  <b>YouTube thumbnails and channel avatars, redrawn as posters.</b><br>
  Every channel becomes a series. Every video is a variant of it.
</p>

<p align="center">
  <a href="https://mbratkowski.github.io/plakat/"><b>Website</b></a> · Chrome extension · Manifest V3 · no build step · no external services · deterministic
</p>

---

Plakat replaces the thumbnails on YouTube with generative posters in five design traditions: **Swiss**, **Bauhaus**, **Constructivism**, a **'60s jazz sleeve** and Japanese **Ma 間** minimalism. The style, palette and layout come from the channel's seed, so a channel always looks like itself, while each video gets its own composition. Channel avatars are drawn from the same series, so the circle next to the title matches the poster above it.

<p align="center">
  <img src="docs/images/before-after.png" alt="The same row of a YouTube feed with Plakat off (original thumbnails and avatars) and on (posters and matching avatars)" width="100%">
</p>

## Highlights

- **One channel, one series.** A seeded RNG per channel picks the palette and the series traits (layout, form vocabulary, tilt). A second RNG per video varies positions and sizes.
- **Avatars that belong.** Avatars next to videos, in search results, in the subscriptions menu, on the watch page and in the channel header use the channel's palette and forms. Comment authors keep their own faces unless you ask otherwise.
- **Reads the title.** Strips emoji and hashtags, splits "Title | subtitle", pulls out episode numbers (`#12`, `odc. 47`, `ep 5`) and the strongest word, and sets type to fit.
- **Stays out of the way.** Hover shows the original, Alt+Shift+P toggles everything, YouTube's duration and progress badges stay on top.
- **Yours to edit.** Pin a style per channel, reroll a series, or build your own style in the editor and share it as JSON.
- **Style by topic (opt-in).** Plakat recognises a channel's topic (tech, reviews, music, gaming, cooking, sport, design) from its titles and from the keywords and category of its watch and channel pages, and can draw its style from that topic's pool: tech channels get Terminal and Kod. A topic, once recognised, stays, and channels without one keep their look.
- **YouTube in poster colours (optional).** A theme repaints YouTube itself: paper and ink everywhere, or the palette and title typeface of the channel's series on its watch and channel pages. Square corners, poster typefaces, light and dark, at least 4.5:1 text contrast. The player is left alone.

<p align="center">
  <img src="docs/images/theme-watch-light.jpg" alt="The watch page with the theme off and with the channel palette theme: the page takes the colours and title typeface of the channel's posters" width="100%">
</p>

## Styles

**Swiss** · grid, grotesque type, a giant number, a circle or rings. Avatar: a monogram beside a quarter circle.
<img src="docs/images/style-swiss.png" alt="Swiss style: three posters, a Short and the channel avatar at three sizes" width="100%">

**Bauhaus** · a grid of primitives in primary colours, lowercase type. Avatar: four shapes from the channel's vocabulary.
<img src="docs/images/style-bauhaus.png" alt="Bauhaus style: three posters, a Short and the channel avatar at three sizes" width="100%">

**Constructivism** · diagonals, a red wedge or circle, a title band, photomontage. Avatar: the wedge and the initial at the channel's angle.
<img src="docs/images/style-konstrukt.png" alt="Constructivist style: three posters, a Short and the channel avatar at three sizes" width="100%">

**Jazz '60** · a record sleeve: duotone photo, a block of colour, one huge word. Avatar: the original avatar in duotone with initials on a bar.
<img src="docs/images/style-jazz.png" alt="Jazz style: three posters, a Short and the channel avatar at three sizes" width="100%">

**Ma 間** · emptiness, a single circle, a serif title, a hairline. Avatar: one circle off centre and a small initial.
<img src="docs/images/style-ma.png" alt="Ma style: three posters, a Short and the channel avatar at three sizes" width="100%">

**Tech styles (opt-in prototypes)** · **Terminal**: a CRT console where a command built from the title prints the title, with scrollback, scanlines and a phosphor cursor; the avatar is the initials and a cursor block. **Kod**: a code editor where the title becomes a function in the channel's language (JS, Python, Rust or Lisp), the episode number is the highlighted line and the full title is the returned string; the avatar is the initials in that language's brackets. Both use JetBrains Mono and stay out of the default pool, so turn them on under **Style** in the options, or turn on style by topic under **Tematy** to give them to tech channels only.

## Install

Plakat is not in the Chrome Web Store yet. Load it unpacked:

1. Clone this repository.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and pick the folder with `manifest.json`.
4. Open YouTube, or reload the tab if it was already open.

## Use

The interface is in Polish.

| | |
|---|---|
| **Hover** | shows the original thumbnail or avatar (can be turned off) |
| **Alt+Shift+P** | turns posters on and off on the page |
| **Ogólne** | on/off, hover reveal, channel avatars, avatars in comments, YouTube theme (off, paper and ink, channel palette) |
| **Kanały** | every channel you have seen, with its avatar and three posters on its real titles; pin a style or reroll the series |
| **Style** | choose which styles take part in the draw, duplicate one to edit it, import and export JSON |
| **Tematy** | turn on style by topic and choose which styles each topic draws from (an empty pool uses the normal one); every channel row shows its detected topic |
| **Editor** | engine, typeface, case, composition, channel name, numbers, duotone photo, density and palettes, previewed on a channel's recent videos and its avatar at 96, 40 and 24 px |

<p align="center">
  <img src="docs/images/options.png" alt="The options page: channels with their avatar and three posters each" width="100%">
</p>

## How it works

```mermaid
flowchart LR
  key["channel + salt + style"] --> c["c(): channel RNG"]
  c --> pal["palette"]
  c --> series["series(): layout, forms, angle"]
  vid["video id"] --> v["v(): video RNG"]
  pal --> thumb["thumbnail poster"]
  series --> thumb
  v --> thumb
  pal --> avatar["avatar"]
  series --> avatar
```

- **Seeds.** `rng("c|channel|salt|style")` picks the palette and feeds the engine's `series()`. `rng("v|video|salt|style")` drives each video's variant and `rng("a|channel|salt|style")` the avatar's. A channel without a pinned style gets one from the pool through `rng("pool|channel|salt")`; with style by topic on, a channel with a topic draws from its topic's pool with the same seed. Thumbnails and avatars run the same `series()`, which is why they always match.
- **Topics.** `src/core/topics.js` holds the keyword table and scores a channel's titles, name, page keywords and category; a topic is given only when one clearly leads. It is stored once in `topics` in `chrome.storage.local` and never recomputed, so more titles cannot change a channel's look. Meta tags are read only on the page the document was loaded for, because YouTube's SPA navigation leaves them stale. No extra requests.
- **Rendering.** Engines return a virtual SVG tree (`h(tag, attrs, ...children)`), which the content script builds with `createElementNS`. YouTube enforces Trusted Types, so there is no `innerHTML` anywhere.
- **YouTube's DOM.** Selectors follow links, ids and custom element names, never class names, which YouTube renames often. Thumbnails are any `/watch?v=` or `/shorts/` link around an `<img>`; avatars are keyed by the nearest `/@handle` or `/channel/…` link. Overlays sit right after the original image and carry a signature that catches recycled elements; an `IntersectionObserver` per pass and a render cache keep scrolling smooth.
- **Theme.** `src/content/theme.js` writes one `<style>` that overrides YouTube's `--yt-spec-*` colour tokens for both of its themes (`html[dark]`). In channel mode the colours come from `P.paletteFor()`, the same first draw of the channel RNG that gives the posters their palette, so nothing a poster draws changes. Typography and square corners are static rules in `content.css` under `html.plakat-theme`, and the player gets YouTube's own token values back.

## Architecture

Classic scripts sharing `globalThis.Plakat`, no bundler. The load order in `manifest.json` is also the dependency order, and each layer only uses the ones before it.

```
src/core/       primitives: seeded RNG, virtual SVG, colour, typography, title analysis, channel topics, i18n
src/engines/    the five style engines and their shared kit
src/poster/     built-in styles and the render pipeline (P.render, P.renderAvatar)
src/store/      settings, seen channels and their topics in chrome.storage.local
src/content/    YouTube adapter: selectors, overlays, thumbnail and avatar passes, optional theme
options/        options page and style editor
popup/          toolbar popup
_locales/pl/    every user-facing string
dev/            style gallery, YouTube mock, end-to-end tests
```

### Writing a style engine

Create `src/engines/<id>.js` and register it:

```js
P.defineEngine('<id>', {
  label, comps, defaults,
  series(x) { /* channel traits, drawn only from x.c() and x.comp(n) */ },
  render(x) { /* thumbnail nodes; per-video variation from x.v() */ },
  renderAvatar(x) { /* 100×100 nodes shown in a circle; x.initials, x.thumbUrl */ },
});
```

Then add the file to `manifest.json`, `options/options.html`, `popup/popup.html` and `dev/gallery.html` (the e2e test checks that these lists agree), add its labels to `_locales/pl/messages.json`, and append a built-in style at the end of `src/poster/styles.js`. Never reorder `c()` calls or built-in styles: both are part of the seed and would restyle every existing channel.

## Development

- **Website.** `docs/index.html` is the landing page that GitHub Pages serves at [mbratkowski.github.io/plakat](https://mbratkowski.github.io/plakat/). Its images and self-hosted fonts live in `docs/assets/`; the README images live in `docs/images/`.
- **Gallery.** Open `dev/gallery.html?style=<id>` from disk to see every variant of a style, with each channel's avatar under its poster and at 96, 40 and 24 px. Add `&salt=<n>` to shift all seeds.
- **End-to-end tests.** `python3 dev/e2e.py [editor]` launches Chromium with the extension against `dev/mock-youtube.html`: old and new YouTube DOM, Shorts, search, the player, the watch page owner, guide subscriptions, comments, the channel header, element recycling, late hydration and Trusted Types, plus search and watch pages for topic detection (style by topic off and on, sticky topics, page meta tags). It prints one line per assertion and saves screenshots to `$TMPDIR/plakat-e2e/`. Needs `pip install playwright && playwright install chromium`.

## Publishing

- **Package.** `python3 dev/package.py` builds `dist/plakat-<version>.zip` with only what the extension loads, and refuses to build when a referenced file is missing or the name or summary is over the Chrome Web Store limits.
- **Store graphics.** `python3 dev/webstore.py` renders the 1280×800 screenshots (Polish and English), the 440×280 promo tile and the 1400×560 marquee into `webstore/`, from `dev/webstore.html` and the mock with the extension loaded.
- **Listing.** [`webstore/listing.md`](webstore/listing.md) holds the descriptions, the single-purpose statement, permission justifications, data-usage answers and a pre-submit checklist.
- **Privacy.** The policy lives at [mbratkowski.github.io/plakat/privacy.html](https://mbratkowski.github.io/plakat/privacy.html) (`docs/privacy.html`). Update it, and its date, whenever the extension stores or reads something new.

## Roadmap

- Music titles ("Artist - Song") should feature the song, not the artist.
- Auto-levels for duotone photos on dark thumbnails.
- A safe zone for YouTube's duration badge in every engine.
- Keyword and mood from the title with Gemini Nano (Prompt API in Chrome).
- More testing on live YouTube: the home page, the watch page sidebar and avatars are so far verified on the mock.

## Credits

Typefaces: [Inter Tight](https://fontsource.org/fonts/inter-tight), [Jost](https://fontsource.org/fonts/jost), [Oswald](https://fontsource.org/fonts/oswald) and [Cormorant Garamond](https://fontsource.org/fonts/cormorant-garamond), bundled from Fontsource under the SIL Open Font License 1.1 (see [`fonts/OFL.txt`](fonts/OFL.txt)).

## License

The code is available under the [MIT License](LICENSE). The bundled fonts keep their own license, the SIL Open Font License 1.1.
