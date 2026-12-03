# AGENTS.md: instructions for AI coding agents

## Scope
Static personal portfolio site of Diana Abdrakhman (KBTU, 3rd year). One page (`index.html`) plus `404.html`.
In scope: content, styling, translations, accessibility, performance.
Out of scope: backend, databases, authentication, analytics, cookies, contact forms, any paid service.

## Commands
- Preview: `python3 -m http.server 8000` → http://localhost:8000/?lang=kk | ru | en
- No build, no package manager, no dependencies. Do not add npm packages or frameworks.
- Deploy: upload the folder contents (including `.htaccess`) to InfinityFree `htdocs/`.

## Conventions
- Plain HTML5, CSS3 and vanilla ES5/ES6 JavaScript only.
- Semantic HTML: one `<h1>`, sections with `aria-labelledby`, real `<button>` for actions and `<a>` for links.
- All visible text goes through i18n: add `data-i18n="section.key"` in HTML and the **same key in kk, ru and en** in `js/i18n.js`. A missing key in any language is a defect.
- Russian text in `index.html` is the no-JS fallback; keep it identical to the `ru` dictionary.
- Colors only through CSS variables in `:root` (black, white, purple `--purple*`, green `--green*`).
- Images: `.webp` + `.jpg` fallback in `<picture>`, explicit width/height, translated `alt`, strip EXIF before committing.
- Respect `prefers-reduced-motion`; keep visible `:focus-visible` styles.
- External links: `target="_blank" rel="noopener noreferrer"`.

## Content rules (must not be broken)
- Only truthful information provided by the author. Never invent achievements, grades, dates, project descriptions or employers.
- Never publish: home address, phone number, grades, ID numbers, documents, photos of other people without permission.
- Do not commit secrets, passwords or hosting credentials.

## Acceptance criteria (summary)
- Site opens over HTTPS with no broken links or missing assets.
- Language can be switched from the header on every screen size; `<html lang>`, title and meta description change with it.
- Layout works at 360px, 768px and 1440px widths without horizontal scrolling.
- No console errors; all images have alt text in all three languages.
- Lighthouse Accessibility ≥ 90.
