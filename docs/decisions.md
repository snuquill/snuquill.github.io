# Decisions

This page records important choices, so that future maintainers know the reasons before they change them. The newest decision is at the bottom.

To add one, copy the headings of an existing entry and use the next number. Do not rewrite an old decision. If it no longer applies, change its status to "Replaced by" with the new number.

## 1. Keep Jekyll and GitHub Pages

**Status:** Proposed, December 2026

**Context.** The maintainers are students who change often. The site is mostly text, and has more than 170 published articles whose addresses must keep working. Its problems were in the templates, photo sizes, and publishing steps, not in Jekyll.

**Decision.** We will keep Jekyll and improve the existing site.

**Alternatives.**

- Astro has better image tools, but every template would need rewriting, and it [has no direct match for Jekyll's permalink patterns](https://docs.astro.build/en/guides/migrate-to-astro/from-jekyll/).
- WordPress gives editors a familiar screen, but needs paid hosting, updates, and security work.
- Next.js with a separate CMS has the most parts to run and to hand over.

**Consequences.** Articles and addresses stay the same, and hosting stays free. Editors still work with text files. If they find that too hard, test an editing tool that saves to GitHub before replacing the site.

## 2. Write search and sharing tags in our own templates

**Status:** Proposed, December 2026

**Context.** The site had no page summaries, share previews, or sitemap. The usual plugin, `jekyll-seo-tag`, reads fields named `image` and `date`. Our articles use `picture_url` and `publish_date`.

**Decision.** We will write these tags in `_includes/head.html` and `sitemap.xml`, without a plugin.

**Consequences.** No article had to be edited, and the site has no extra dependency. We must update the tags ourselves if search engines change their advice. The [Google article guide](https://developers.google.com/search/docs/appearance/structured-data/article) describes the current fields.

## 3. Use a darker orange for text and menus

**Status:** Proposed, December 2026

**Context.** The original orange, `#FB4E26`, has a contrast of 3.38:1 on white. The [accessibility standard WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html) asks for at least 4.5:1 for normal text.

**Decision.** We will use `#CC330D` for text and menus. The feather logo keeps the original orange.

**Consequences.** Contrast is 5.19:1 on white and 4.58:1 with the pale pink. The website's orange is now slightly darker than the printed magazine's.
