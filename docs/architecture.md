# Architecture

This page is a map of the website for people who change its code. It names the parts and the rules that must stay true. Search for a file by name to find it.

## The big picture

The site is static. There is no server program and no database. GitHub turns text files into HTML, and visitors download the result.

```text
Editor commits to main
        |
        v
GitHub Pages runs Jekyll  <---  _articles, _data, _pages, categories
        |                       _layouts, _includes, assets
        v
snuquill.com (HTML and CSS)
        |
        v
Visitor's browser  --->  Amazon S3 (photos and PDFs)
                   --->  Google Fonts and Google Analytics
                   --->  YouTube, jQuery, and Slick (homepage only)
```

## Where things live

| Path | What it does |
|---|---|
| `_articles/` | One Markdown file for each article |
| `_data/` | Homepage picks, editions, magazine issues, and staff |
| `_pages/` | Information pages such as Who We Are and Join Us |
| `categories/` | One small file for each numbered page of each section, and the archives pages |
| `index.html` | The homepage |
| `_layouts/article.html` | The page around an article. Also works out the edition label |
| `_layouts/category.html` | A section's article list and page numbers |
| `_layouts/default.html` | The page around everything else |
| `_includes/head.html` | The page head for every layout: title, summary, share preview, search data, styles, and Google Analytics |
| `_includes/navigation.html`, `_includes/footer.html` | The top and bottom of every page |
| `assets/css/style.css` | Shared styles, colors, homepage, and slider |
| `assets/css/article.css`, `features.css`, `archives.css`, `staff.css` | Styles for one kind of page |
| `sitemap.xml`, `robots.txt` | Information for search engines |
| `_config.yml` | Site name, address, collections, and files to leave out of the site |

Article 220 is a special case. It loads its own interactive program from `_includes/220_conway_interactive.html`.

## Rules that must stay true

- **Article addresses never change.** Other sites link to `/article/<number>/`. Do not rename or renumber a file in `_articles`.
- **Everything clickable is a real link.** Use `<a href>`, not `onclick`. Otherwise keyboard users and search engines cannot follow it. To make a whole card clickable, give the card the class `card` and its headline link the class `card-link`.
- **Each page has one `<h1>`.** In an article, the headline is the `<h1>`.
- **All head tags live in `_includes/head.html`.** Do not add a second `<head>` to a layout.
- **Brand colors come from the variables in `style.css`.** `--Main-Color` and `--Sub-Color` are readable together. Check the contrast before you change either one. Some greys are still written directly in the style files.
- **The CSS version number goes up when a style changes.** Links in `head.html` end in `?v=5`. Increase the number so that returning visitors get the new styles.
- **`docs/` stays off the public site.** `_config.yml` excludes it. Without that line, GitHub Pages would publish each file as a web page.

## What GitHub's build does differently

GitHub Pages uses [its own fixed versions](https://pages.github.com/versions.json) of Jekyll and its plugins. It ignores this repository's `Gemfile`, and it runs only an approved list of plugins. A feature that works on your computer can therefore fail on the live site. The [development guide](development.md#preview-the-site-on-your-computer) explains how to use the same versions as GitHub.
