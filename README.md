# Farul Wananda CV

A compact bilingual curriculum vitae built with Astro. The static site provides Indonesian and English pages, a theme control, and an A4 print layout.

The CV is published and indexable. `src/data/cv.ts` has a `draft` flag: while it is `true`, both locales carry `noindex` and `bun run deploy` refuses to publish. Set it back to `true` to take the CV out of search while you rework it.

## Development

Requires Bun 1.4.2 or newer.

```sh
bun install --frozen-lockfile
bun run dev
```

Open `/en/` or `/id/`. The root URL redirects to `/en/`.

## Content and checks

Edit shared facts and localized text in `src/data/cv.ts`. Keep official names, dates, URLs, and technology names consistent across both languages. Review both pages and their print output after content changes.

```sh
bun run check
bun run build
bun run deploy:dry-run
```

## Cloudflare deployment

The Worker serves static files from `dist` on the custom domain `cv.farulwananda.my.id`; Astro uses the same domain for canonical URLs and the sitemap (`astro.config.mjs`, `public/robots.txt`). The apex domain `farulwananda.my.id` belongs to the portfolio. Deploy with `bun run deploy`, which runs the checks, builds, and refuses to publish a draft.

No database, API binding, or runtime secret is required.
