# Monarch site

The public site is Leonardo's one page agency site. It lives at the root of this repo.

## Files at the root

- `index.html` is the live page. One page, no build step.
- `style.css` holds all the styles. No webfonts, no framework.
- `logo.webp` and `mark.png` are the logo and the crown mark. `mark.png` is also the favicon.
- `server.js` is a small static server for local use. `package.json` holds the start script.
- `screenshots/` holds the phone and desktop screenshots of the page.
- `old-site/` holds the previous page and its one pager, with their fonts and images, kept as a record. Nothing links to it. Do not use it for new work.

## Rules

- Keep the palette to night #0D0A06, gold #C9A15A, gold light #E3C48C, cream #F2E8D5 and ink #1A1207.
- Plain words, short sentences, no em dashes, no promises of results.
- The page must work at phone width first, then desktop.

## Run locally

    npm start

Then open http://localhost:3000/ .

## Host

Vercel, project `monarch-growth`. Framework preset Other, build command empty, output directory empty.
