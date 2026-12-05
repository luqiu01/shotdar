# Shotdar 一帧假日

**A guide to 555 photo spots in 13 U.S. cities, with a photo-personality quiz that picks your spots. For each spot: where to stand, when to go, and what to wear.**

**Live:** [shotdar.luciamakes.com](https://shotdar.luciamakes.com) · English and 中文 · Built by [Lu Qiu](https://luciamakes.com) with Claude and Claude Code

![Shotdar New York page](docs/shotdar-nyc.png)

## What's in it

- **13 cities and regions**: New York, Los Angeles, San Francisco, the Bay Area, Seattle, Chicago, Boston, Las Vegas, Miami, San Diego, Honolulu, New Orleans and Washington, D.C.
- **555 spots**, 67 of them seasonal (blossoms, fall color, holiday events), plus film and TV locations.
- **Photo-type quiz**: 7 questions about style, personality, gear and habits map you to one of 6 photo types, and each city ranks spots for your type.
- **Per spot**: where to stand, best time and light, crowd level, what colors to wear, and filters such as indoor, night, early bird, couples, no hiking and quiet.
- **Map view** with 3D terrain (three.js), weather from Open-Meteo, and saved spots.
- **Search-friendly pages**: a guide page per city in each language, and a share page per spot with its own preview card.
- Installable as an app (web manifest and service worker).

## Photos

Every photo is from **Wikimedia Commons under a Creative Commons license**, with the author and license on the image. If no photo could be confirmed as the actual place, the spot shows a name card instead of a stand-in photo. The full list of 516 photos, authors, licenses and source links is in [CREDITS.md](CREDITS.md).

## Layout

```
site/                  the deployed site (static files, no build step)
  index.html           home and quiz
  <city>/index.html    city app        <city>/guide.html, guide-en.html   guide pages
  <city>/s/<n>.html    share pages     <city>/photos/                     photos
  <city>/geo.json      terrain for the 3D map
  about/  icons/  lib/ (three.js)  sitemap.xml  sw.js
CREDITS.md             photo credits
```

## Run it

```
cd site && python3 -m http.server 8000   # then open http://localhost:8000
```

Deployed on Netlify by uploading the `site` folder. QR codes, share cards and `sitemap.xml` use `https://shotdar.luciamakes.com` as the base address.

## License

The code and writing are © Lu Qiu. Photos keep their own Creative Commons licenses; see [CREDITS.md](CREDITS.md).

![Shotdar home page](docs/shotdar-home.png)
