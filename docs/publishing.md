# Publishing guide

Use this guide to change the content of the website. You can do every task in a browser on GitHub. For the exact meaning of each field, see the [content reference](reference.md).

- [Publish an article](#publish-an-article)
- [Correct a published article](#correct-a-published-article)
- [Change the homepage](#change-the-homepage)
- [Add a magazine issue](#add-a-magazine-issue)
- [Update the staff page](#update-the-staff-page)
- [Open or close recruiting](#open-or-close-recruiting)
- [Start a new semester](#start-a-new-semester)

## Before you start

You need:

- A GitHub account with write access to this repository.
- Access to the S3 bucket, if you will upload a photo or a PDF. Ask the Editor-in-Chief or a Website Administrator. If you cannot get access, use a photo address from an earlier article, or ask someone with access to upload yours.

## Publish an article

### 1. Prepare and upload the photo

1. Save a web copy of the photo as WebP, 2560 pixels wide, at 92% quality. It stays sharp on high-resolution screens, and is usually less than 700 KB. If the photo is narrower than 2560 pixels, keep its width. [Squoosh](https://squoosh.app) does this in the browser. Keep the full-size original outside this repository.
2. In the [Amazon S3 console](https://console.aws.amazon.com/s3/), open the bucket `snuquill-public-s3`, open the folder `photo/article/`, and upload the photo. Use a file name without spaces.
3. Copy the photo's web address. It looks like this:

	```text
	https://snuquill-public-s3.s3.ap-northeast-2.amazonaws.com/photo/article/your-photo.jpg
	```

4. Open the address in a private browser window. If the photo does not appear, readers cannot see it either.

### 2. Create the article file

1. Open the [`_articles` folder](../_articles). Find the highest number in use, and add 1. GitHub sorts names alphabetically, so `99.md` is at the bottom of the list even when `240.md` exists. If the last article is `240.md`, yours is `241.md`. Never reuse a number, because the number is the article's web address.
2. Select **Add file > Create new file**, and name the file `241.md`.
3. Paste this template, and replace the values:

	```yaml
	---
	layout: article
	title: "Your headline"
	article_id: 241
	category: "FEATURES"
	author_name: "Kim Minji"
	picture_url: "https://snuquill-public-s3.s3.ap-northeast-2.amazonaws.com/photo/article/your-photo.jpg"
	publish_date: 2026-12-23T09:16:11.000Z
	modified_date: 2026-12-23T09:16:11.000Z
	---
	```

4. Set `category` to one of these values, in capitals: `FEATURES`, `SNU_SOCIETY`, `ARTS_CULTURE`, `OPINION`, or `SHORT_ARTICLES`.
5. Change the day in `publish_date` and `modified_date` to today. You can leave the time as it is. Times are in UTC, so `09:16` is 18:16 in Seoul.
6. If the headline contains double quotation marks, put a backslash before each one: `"What \"Kicks\" Mean"`.
7. Spell the author's name exactly as in their earlier articles.
8. Paste the article below the second `---`, in [Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax). Leave a blank line between paragraphs. Use `##` for section headings, because the headline is already the page's main heading.

**An article goes live as soon as you commit it to `main`, even if `publish_date` is in the future.** To prepare an article early, commit it to a new branch and open a pull request.

### 3. Commit and check

1. Select **Commit changes**, and write a message such as `Add article 241`. Then choose one option:

	- **If this is your first article,** select **Create a new branch for this commit and start a pull request**. Ask a Website Administrator to check and merge it. The article goes live after the merge.
	- **If you have done this before,** select **Commit directly to the `main` branch**.

2. Open the repository's **Actions** tab, and wait for **pages build and deployment** to show a green check mark.
3. Open `https://snuquill.com/article/241/`. Check the photo, headline, author, and edition label.
4. Open the article's section page, and check that the article is in the list.

Browsers can show an old copy for up to 10 minutes. If something is wrong, see [Fix a problem](development.md#fix-a-problem).

If you publish several articles on the same day, the one with the latest time in `publish_date` appears first. Change the seconds to set the order, for example `T09:16:01.000Z` and `T09:16:02.000Z`.

### 4. Check the section's page count

Each section list shows 10 articles per page, and each page needs its own file in `categories/`. For example, `categories/opinion/4.html` shows Opinion articles 31 to 40. The site already has spare files, and readers see no link to a page until it has articles.

When a section fills its last file, add the next one:

1. Copy the highest-numbered file in the section's folder.
2. Name the copy with the next number.
3. In the copy, increase the number in both `page_num` and `permalink`.

## Correct a published article

1. Open the article's file in `_articles`, and select the pencil icon.
2. Make the correction.
3. Set `modified_date` to today. Do not change `publish_date`, because it controls the article's position and edition.
4. Commit the change with a message that says what you corrected.

## Change the homepage

The three newest articles appear under **Recent Articles** automatically. You choose the rest.

| Part of the homepage | Where to change it |
|---|---|
| Lead story | `top_article` in `_data/homepage.json` |
| Editor's Picks | `editors_picks` in `_data/homepage.json` |
| Recruiting banner | See [Open or close recruiting](#open-or-close-recruiting) |
| Magazine covers | Automatic. The three newest issues in `_data/archives.json` |
| Quill Videos and Photojournals | `index.html`. Follow the pull request steps in [CONTRIBUTING.md](../CONTRIBUTING.md) |

**A missing comma in a `.json` file stops the whole site from publishing.** The old version stays online until you fix it. Every line inside a group needs a comma at the end, except the last line.

The lead photo fills its box, so its left and right sides are cropped on phones. Choose a photo with the subject in the middle.

## Add a magazine issue

1. Upload the PDF to the `magazine/` folder of the S3 bucket. Export it for screen, not for print. Readers download the whole file, often on a phone.
2. Upload the cover image to `photo/magazine/`.
3. In `_data/archives.json`, copy the first line that starts with `{ "volume"`, and paste it above itself.
4. Change `volume`, `cover_image`, and `pdf`. Write the volume as a plain number: `86`, not `"86"`.
5. Commit, and then check the [archives page](https://snuquill.com/archives/1).

## Update the staff page

1. Upload each new photo to `photo/staff-profile/` in the S3 bucket, in a folder for the edition, such as `86th+members`.
2. Ask each member whether they agree to show their photo and email address. The page is public.
3. In `_data/members.json`, find the team, and edit its `members` list.
4. If a member has no photo, set `image` to `""`. The page shows a placeholder picture.
5. Commit, and then check the [staff page](https://snuquill.com/members).

## Open or close recruiting

To open recruiting:

1. Replace `assets/images/ad.jpg` with a banner that shows the current dates. Keep the same file name and a similar shape. The current banner is 1751 by 177 pixels.
2. In `_pages/joinus.html`, find the line that contains `Applications are currently closed`. Replace the whole line with these two lines, and change the link and the deadline:

	```html
	<br>📌 Apply <a href="https://forms.gle/your-form" target="_blank" rel="noopener">here</a>.
	<br>📌 Complete the application form by Sunday, March 7, 23:59.
	```

3. In `_data/homepage.json`, set `recruiting_open` to `true`. The banner appears on the homepage.

To close recruiting:

1. In `_data/homepage.json`, set `recruiting_open` to `false`.
2. In `_pages/joinus.html`, replace the two lines about the form and the deadline with this line:

	```html
	<br>📌 Applications are currently closed. Follow <a href="https://www.instagram.com/snuquill/" target="_blank" rel="noopener">@snuquill</a> on Instagram for the next recruitment.
	```

## Start a new semester

1. Add the new edition at the top of `_data/editions.yml`. Set its `start` to the previous edition's `end`, so that no article falls between them:

	```yaml
	- name: "87th Edition"
	  sem: "2027 Spring"
	  start: 2027-04-01
	  end: 2027-10-30
	```

	Articles published outside every edition's dates show no edition label.

2. [Update the staff page](#update-the-staff-page).
3. [Open recruiting](#open-or-close-recruiting), and set a reminder to close it on the deadline.
4. [Add the new magazine issue](#add-a-magazine-issue) after it is printed.
5. Choose a new lead story and new Editor's Picks.
6. If the maintainers are changing, complete the [handover checklist](handover.md#handover-checklist).
