# Shoebox: Receipt & Warranty Vault

A web app that reads a receipt photo on your own PC and reminds you before a warranty or return window ends. It works offline, needs no account, and never uploads your photos.

**Open it:** https://hbahadirz.github.io/shoebox/

## Run locally

There is no build step. Serve the folder with any static server and open the address it prints:

```bash
npx serve .
```

## Layout

- `index.html`, `css/`, `js/` – the app
- `js/ocr.js`, `vendor/tesseract/` – on-device text recognition
- `js/parse.js`, `js/dates.js` – finding the details and dates in a receipt
- `sw.js`, `manifest.webmanifest` – offline use and installation
- `store-assets/` – store screenshots
