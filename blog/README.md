# Blog — how to add a post

The blog is plain static HTML served by GitHub Pages from this repo. No build step for
content; Tailwind CSS is already compiled (run `npm run build:css` only if you add new
utility classes).

1. Copy `_template.html` to `blog/<slug>.html` and fill in the title, description, OG tags,
   canonical URL, JSON-LD dates, the `<time>`/`<h2>` and the `.blog-prose` body. Remove the
   `noindex` meta from the copy.
2. Add a card to the list in `blog/index.html` (copy the existing `<li>` block).
3. Add an `<item>` to `../feed.xml` and bump `lastBuildDate` (RFC 822 date, e.g.
   `Thu, 31 Dec 2026 12:00:00 +0000`).
4. Add the new URL(s) to `../sitemap.xml` with today's `lastmod`.
5. Commit and push to `main`; GitHub Pages deploys in about a minute. Check the page at
   `https://changelinglabs.com/blog/<slug>.html`, then use "Request indexing" in Google
   Search Console once it is set up.

Conventions: British spelling, plain English, no exclamation marks, link to the apps with
root-relative paths (`/pulse/about.html`). Prose styles live under `.blog-prose` in
`../src/input.css`.
