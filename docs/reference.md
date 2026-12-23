# Content reference

This page lists every content file, its fields, and its allowed values. For steps, see the [publishing guide](publishing.md).

## Articles: `_articles/<number>.md`

The file name sets the web address. `_articles/240.md` becomes `/article/240/`.

| Field | Required | Value | Used for |
|---|---|---|---|
| `layout` | Yes | `article` | Selects the page design |
| `title` | Yes | Text in double quotation marks | Headline, browser tab, share preview |
| `article_id` | By convention | Same number as the file name | Nothing on the site reads it |
| `category` | Yes | `FEATURES`, `SNU_SOCIETY`, `ARTS_CULTURE`, `OPINION`, or `SHORT_ARTICLES` | Section list. Any other spelling keeps the article out of every section |
| `author_name` | Yes | Text in double quotation marks | Byline and search data |
| `picture_url` | Yes | Full `https://` address | Lead photo, list thumbnail, share preview |
| `publish_date` | Yes | `YYYY-MM-DDTHH:MM:SS.000Z`, in UTC | Order in lists, edition label, search data. It does not delay publication |
| `modified_date` | No | Same format | Search data and sitemap. Without it, the site uses `publish_date` |
| `description` | No | One or two sentences | Search and share summary. Without it, the site uses the start of the article |
| `view_count` | No | Number | Unused. Older articles have it, and new articles do not need it |

## Homepage: `_data/homepage.json`

| Field | Value |
|---|---|
| `recruiting_open` | `true` shows the recruiting banner, and `false` hides it |
| `top_article` | `title`, `summary`, `image` (full address), and `link` (for example `/article/229`) |
| `editors_picks` | A list of items with `section`, `title`, and `link`. The desktop layout has four columns |

## Editions: `_data/editions.yml`

| Field | Value |
|---|---|
| `name` | For example `"86th Edition"` |
| `sem` | For example `"2026 Fall"`. The site adds the word "Semester" |
| `start`, `end` | `YYYY-MM-DD`. An article gets this edition's label when its `publish_date` is after `start` and before `end` |

## Magazine issues: `_data/archives.json`

| Field | Value |
|---|---|
| `volume` | A number without quotation marks. The site sorts issues by it, newest first |
| `cover_image` | Full address of the cover image |
| `pdf` | Full address of the PDF |

## Staff: `_data/members.json`

The file holds a list named `teams`. Each team has a `name` and a list named `members`.

| Field | Value |
|---|---|
| `name` | Name to display |
| `role` | Role to display. Use `<br>` to start a new line |
| `email` | Public email address |
| `image` | Full address of the photo, or `""` for the placeholder |

## Section pages: `categories/<section>/<number>.html`

| Field | Value |
|---|---|
| `layout` | `category` |
| `title`, `intro` | Text at the top of the page |
| `category` | Must match the articles' `category` |
| `page_num` | The page number, which must match the file name |
| `link` | The section's folder name, used in the page links |
| `permalink` | The page's web address, for example `/opinion/4` |

## S3 folders

The bucket is `snuquill-public-s3` in the Seoul region (`ap-northeast-2`). Everything in these folders is public.

| Folder | Contents |
|---|---|
| `photo/article/` | Article photos |
| `photo/magazine/` | Magazine covers. A few are in `magazine/` |
| `photo/staff-profile/` | Staff photos, with a folder for each recent edition |
| `photo/photojournal/` | Homepage photojournal pictures |
| `magazine/` | Magazine PDFs |

Some older PDFs use a CloudFront address that starts with `https://d73cu3lr763ke.cloudfront.net/`. Do not turn off that CloudFront distribution without moving those links first.
