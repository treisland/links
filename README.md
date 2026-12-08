# Tre Island — Link Hub

A free Linktree replacement: a single-page personal link hub for Tre Island
(@treislandtech), hosted free on GitHub Pages at
https://links.treislandtech.com/.

## What's here

- `index.html` — the whole site: bio, link buttons, featured video card,
  JSON-LD Person schema (`sameAs` for SEO), Open Graph + Twitter card tags.
- `CNAME` — custom domain (`links.treislandtech.com`).
- `robots.txt`, `sitemap.xml` — SEO basics.

## DNS

At the registrar (Namecheap), add a CNAME record:

| Host  | Type  | Value               |
|-------|-------|---------------------|
| links | CNAME | treisland.github.io |

## Deploy

Published with GitHub Pages from the `main` branch; a push to `main`
rebuilds the site.

## Editing links

All links live in `index.html` — each button is one `<a>` tag, so updating
a URL is a one-line edit.
