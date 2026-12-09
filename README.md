# Patwardhan High School website

Bilingual (Marathi and English) website for Bharat Shikshan Mandal and Patwardhan High School, Ratnagiri.

Live preview: https://claude.ai/artifact/UWMgd25c8P7KPjUeeUW3tF

## What's in here

| Path | What it is |
| --- | --- |
| `index.html` | The whole site in one file: markup, styles, script and embedded images |
| `archive/original-index.html` | The site before the redesign, kept for comparison |
| `docs/redesign-notes.md` | The audit, the design direction and what changed |

## Run it locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## How the site works

- **Pages:** every page is a `.page` block inside `<main>`. A small hash router at the bottom of the file shows one at a time (`#home`, `#history`, `#results`, `#contact` and so on), so links can be bookmarked.
- **Languages:** text that changes with the language has a `data-i` number. The `TRANSLATIONS` array in the script holds each string as `[English, Marathi]`. Marathi is the default. The language switch sits in the header.
- **Home hero:** a 3D exercise book built from CSS transforms. "Open the notebook" turns the cover and then a page.
- **Images:** the emblem, management photos and posters are embedded as base64 data URIs, so the file works offline.

## Editing text

1. Find the `data-i` number on the element you want to change.
2. Edit that entry in `TRANSLATIONS`, both the English and Marathi strings.
3. To add a new string, append a new `[English, Marathi]` pair to the end of the array and use its index in the markup.

## Design

The look follows a "school register" direction: warm paper neutrals, the school's ink blue (`#1f3f9a`) as the one accent and yellow only as a highlighter mark. Headings use Noto Serif / Noto Serif Devanagari and body text uses Noto Sans / Noto Sans Devanagari, loaded from Google Fonts. Body text is justified and runs the full window width. Design tokens live at the top of the `<style>` block in `:root`.

## Known limitations

- Video thumbnails and the welcome video load from YouTube and bsmphsrtn.com. Some hosts block outside media, so the video cards fall back to plain dark tiles there. Embedding the school's own photos and videos fixes this.
- The contact form has no server. It opens an email to the school office instead of sending anything.
