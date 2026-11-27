## AIxSZISZ

An AI-usage guide for Széchenyi István Szakkollégium (a Hungarian university honors college), published as a single-page static site.

### What it does

The site is maintained for the honors college's Scientific Council (SZTT — Szakmai Tudományos Tanács) and holds three things: prompting-practice guidance for academic writing, a filterable directory of 124 AI tools organized by the nine steps of the research process, and the council's AI-use policy for student academic work. The content is in Hungarian; this README is written for an international audience, since the site's own audience is Hungarian-speaking students.

### How it's built

Plain HTML, CSS and JavaScript in a single file (`public/index.html`) — no framework, no build step. Filtering by research step, by price tier, and by free-text search runs client-side against `data-*` attributes on each row/card. It deploys to Cloudflare Workers as a static-assets site, configured in `wrangler.jsonc` (`assets.directory: "./public"`).

Live: https://aixszisz.zsebehazybalint.workers.dev/

### Running it locally

```
git clone https://github.com/zsebehazybalint-dev/AIxSZISZ.git
cd AIxSZISZ
npx wrangler dev
```

This serves `./public` the same way Cloudflare serves it in production. There's nothing to install and no build step — you can also just open `public/index.html` directly in a browser.

### Scope

This is a content page with light client-side interactivity, not an application — no backend, no data pipeline, no persistence. It's roughly 90% finished; the remaining work is content and policy wording, expected to settle in December 2026, not the site's mechanics.
