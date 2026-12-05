# Diana Abdrakhman — Personal Website

Trilingual (Kazakh / Russian / English) personal portfolio site for KBTU Software Engineering **TSIS #01** ("Vibe-Coded Personal Website").

- **Author:** Diana Abdrakhman, 3rd-year student, KBTU (Computer Engineering and Software)
- **Hosting:** InfinityFree, free subdomain, HTTPS
- **Stack:** plain HTML5 + CSS3 + vanilla JavaScript. No build step, no frameworks, no dependencies.
- **AI assistance:** first version generated with Claude (Anthropic, model Claude Opus 5.5), then reviewed and edited by the author.

## Structure

```
index.html          single page: hero, about, education, achievements, experience, projects, plans, moments, contact
404.html            trilingual error page
.htaccess           HTTPS redirect, security headers, caching, custom 404
css/style.css       all styles (dark theme: black / white / purple / green), responsive breakpoints 900px and 520px
js/i18n.js          translation dictionary: kk, ru, en (same keys in every language)
js/main.js          language switcher, mobile menu, scroll reveal, e-mail assembly, orb parallax
assets/orb.svg      generated low-poly decorative graphic
assets/favicon.svg  "DA" monogram
assets/img/         author's own photos, resized, EXIF/GPS metadata removed (.webp + .jpg fallback)
```

## How languages work

1. Every translatable element has `data-i18n="key"` (text) or `data-i18n-attr="attr:key"` (e.g. `alt`, `content`, `aria-label`).
2. `js/i18n.js` holds `window.I18N = { kk: {...}, ru: {...}, en: {...} }`.
3. `main.js` picks the language in this order: `?lang=` URL parameter → value saved in `localStorage` → browser language → `ru`.
4. On switch it updates the text, `<html lang>`, `<title>`, meta description and `aria-pressed` on the buttons, and writes `?lang=` into the URL so a link can be shared in a specific language.
5. Without JavaScript the page still shows complete Russian content (reveal animations are only enabled when the `js` class is present on `<html>`).

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/?lang=kk
```

## Deploy to InfinityFree

1. Create a free account and a free subdomain (e.g. `diana.free.nf`) in the InfinityFree client area.
2. Open **File Manager** (or connect over FTP) and go to `htdocs/`.
3. Upload **everything inside this folder** (including the hidden `.htaccess`) into `htdocs/`. `index.html` must sit directly in `htdocs/`.
4. In the control panel, turn on the free SSL certificate for the subdomain and wait until it is issued.
5. Open `https://<your-subdomain>/` and test every language, link, image and the mobile layout.

## Releases and caching

CSS and JS are cached by browsers for 7 days (`.htaccess`). When `css/` or `js/` files change, bump the `?v=` query in `index.html` (e.g. `?v=1.1.1`) so visitors load the new files.

## Privacy

- No analytics, advertising cookies, forms or server-side code; no personal data is collected.
- The host (InfinityFree) sets a technical `__test` anti-bot cookie; fonts load from Google Fonts. Both are stated in the on-page privacy note.
- Only the language choice is stored in the visitor's own browser (`localStorage`).
- No home address, phone number, grades or documents are published.
- Photos are the author's own; all metadata (including GPS location) was removed before upload.
- The e-mail address is assembled by JavaScript to reduce scraping by spam bots.

## Third-party components and licenses

| Component | Source | License |
|---|---|---|
| Unbounded font | Google Fonts | SIL Open Font License 1.1 |
| Manrope font | Google Fonts | SIL Open Font License 1.1 |
| Photos | Author's own | © Diana Abdrakhman, all rights reserved |
| orb.svg, favicon.svg | Generated for this project | Same as project code |

Project code: MIT License © 2026 Diana Abdrakhman.
