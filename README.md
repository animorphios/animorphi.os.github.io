# Animorphi portfolio

![Animorphi](assets/og.jpg)

Portfolio site for Animorphi: websites, automation and AI video.

**[Open the site](https://animorphios.github.io/animorphi.os.github.io/)**

## Features

- Three languages: English, Ukrainian and Russian. The choice is saved, and `?lang=uk` opens a specific version.
- Scroll animations with GSAP and smooth scrolling with Lenis. They turn off when the visitor prefers reduced motion.
- Interface previews of my own products, built in plain HTML and CSS.
- Service links that open Telegram with a message already started in the visitor's language.
- No framework and no build step.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Structure

| Path | What it holds |
|---|---|
| `index.html` | Page, styles, scripts and translations (`I18N`) |
| `assets/` | Images, video clips and vendored libraries |

Contacts are set in the `CONTACTS` object in `index.html`. Add new text to all three languages.
