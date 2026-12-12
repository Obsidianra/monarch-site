# Monarch site

This is the static site for Monarch, partner activation for crypto exchanges and prop firms.

## Files

- `index.html` is the home page. It is a copy of the live page at
  https://monarch-growth.vercel.app/ . Keep the design, the palette, the fonts,
  the sections and the words as they are. Only change content when Leonardo asks
  for it. Two parts differ from the old live page: the footer has a link to
  `one-pager.html`, and the pricing block in the How it works section uses the
  new model (7 days free, $150 on day 8, then $1,000 a month from month two).
  Keep the anchors `#top`, `#what`, `#how`, `#for`, `#results`, `#contact`.
- `one-pager.html` is a separate print-friendly sales page.
- `fonts/` and `img/` hold the assets used by both pages.
- `server.js` is a small static file server. It has no dependencies.
- `package.json` holds the start script.

## Run locally

    npm start

Then open http://localhost:3000/ .

## Host

The site is hosted on Vercel as the project `monarch-growth`, at
https://monarch-growth.vercel.app/ .

Settings: framework preset **Other**, build command empty, output directory empty.
There is no build step.
