# SciLens media library

Every SciLens image in one place, served free over a CDN so any tool (a Claude chat, an artifact, a design app) can load it.

Load any file as:

    https://cdn.jsdelivr.net/gh/aakarsh545/scilens-media@main/<path>

(or `https://raw.githubusercontent.com/aakarsh545/scilens-media/main/<path>`). Both allow loading from other sites, so images can be drawn on a canvas and exported as PNG or video.

## What's here

- `index.json`: every file, with its size in pixels, and for sample photos the pins, the credit and whether it may be used in posts.
- `samples.json`: all 25 SciLens sample reports: title, question, topic, photo, pins, and the report text at Brief, Balanced and In depth.
- `photos/`: the 25 sample report pictures. 7 are real photos (`kind: "real photo"`); 18 are generated teaching illustrations. Use only real photos in posts.
- `app-screens/`: real screenshots of public SciLens pages.
- `store/`: the published Google Play images.
- `brand/`: logo (`icon-512.png`, `logo-1024.png`), icons, share image, brand board, Nunito font.
- `video/`: the logo reveal.
- `posts/`: finished Instagram posts.

- app-screens/older-website/ and store/older/: the site and Play images from before the December 2026 redesign. Fine for "then and now" posts; prefer the current ones otherwise.

## Rules

- Pexels photos (pool, cold glass, truss bridge, leaf) need no credit.
- CC BY / CC BY-SA photos (soap film, magnetic field, frost) need a credit line in the caption: "Photo: <author>, <license>". Their `credit` field has it.
- Pins are fractions of the photo's width and height from the top-left.
- Add new files with a commit; jsDelivr may cache `@main` for up to a day, so for a brand-new file use its `raw.githubusercontent.com` link.
