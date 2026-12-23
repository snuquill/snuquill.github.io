# Development guide

Use this guide to preview the site, change its design, and fix problems. To add or edit content, use the [publishing guide](publishing.md) instead.

## Preview the site on your computer

GitHub builds the live site with Jekyll 3.10.0. These steps install that version. Do not use `bundle exec jekyll serve`, because this repository's `Gemfile` asks for a different version, 4.4.1, and that command also rewrites `Gemfile.lock`.

The commands are for PowerShell on Windows, and were last tested in December 2026 with Ruby 3.3. On a Mac, install Ruby 3.3 first. The other steps are similar, but nobody has tested them.

### Set up once

1. Install [Git](https://git-scm.com/downloads).
2. Install Ruby 3.3 with its build tools:

	```powershell
	winget install RubyInstallerTeam.RubyWithDevKit.3.3
	```

3. Close PowerShell, and open a new window.
4. Install the same Jekyll version and plugins as GitHub. This step can take more than 10 minutes, because it compiles some parts:

	```powershell
	gem install github-pages webrick
	```

5. Download the repository, and open its folder:

	```powershell
	git clone https://github.com/snuquill/snuquill.github.io.git
	cd snuquill.github.io
	```

6. Check the version. The answer must be `jekyll 3.10.0`, or the version shown on [GitHub's list](https://pages.github.com/versions.json):

	```powershell
	$env:JEKYLL_NO_BUNDLER_REQUIRE = "true"
	jekyll -v
	```

	The first line tells Jekyll to ignore the `Gemfile`. Without it, Jekyll stops with `Bundler::GemNotFound`.

### Start the preview

1. In the repository folder, run:

	```powershell
	$env:JEKYLL_NO_BUNDLER_REQUIRE = "true"
	jekyll serve
	```

	Run the first line once in each new PowerShell window.

2. When you see `Server running`, open <http://localhost:4000>.
3. Edit and save a file. Jekyll rebuilds the site in about 10 to 30 seconds. Then refresh the browser.
4. To stop the preview, press **Ctrl+C**.

If you change `_config.yml`, stop the preview and start it again. Jekyll reads that file only when it starts.

A warning that says `Excerpt modified in _pages/members.html` is normal.

## Make a change

1. Get the latest version, and create a branch:

	```powershell
	git switch main
	git pull
	git switch -c your-name/topic
	```

2. Make the change, and preview it.
3. Complete the checks in the next section.
4. Commit and push the branch. Replace the file name and the message with your own:

	```powershell
	git add assets/css/style.css
	git commit -m "Fix the footer spacing on phones"
	git push -u origin your-name/topic
	```

5. Open a pull request on GitHub.

A branch does not change the live site. The site changes when the pull request is merged into `main`.

## Checks before you merge

Nothing checks a change automatically yet, so do this by hand:

- [ ] Open the homepage, one section page, one article, the archives, and the staff page.
- [ ] Look at each page at phone width. In most browsers, press **F12**, and then select the phone icon.
- [ ] Press **Tab** through a section page. You can see which article is selected, and **Enter** opens it.
- [ ] Open the last page number of each section you changed. It shows at least one article.
- [ ] Check that PowerShell shows no line with `Error`.
- [ ] If you changed a file in `assets/css`, increase the `?v=` number in `_includes/head.html`.
- [ ] If you changed a color, check that its contrast is at least 4.5:1 with a [contrast checker](https://webaim.org/resources/contrastchecker/).

## Undo a change

If a bad change is live, undo it first and find the cause later.

**If the change came from a pull request:** open the merged pull request on GitHub, select **Revert**, and merge the new pull request.

**If the change was committed directly to `main`:** find the commit's code in the repository's commit list, and then run these commands with that code:

```powershell
git switch main
git pull
git revert 1a2b3c4
git push
```

`git revert` adds a new commit that cancels the old one. It keeps the history, so it is safe on a shared branch. Do not use `git push --force` on `main`.

## Fix a problem

| What you see | Likely cause | What to do |
|---|---|---|
| New commits do not appear on the site | The build failed, and the old version is still online | Open the **Actions** tab, and select the failed **pages build and deployment** run to read the error |
| The build fails after you edit a `.json` file | A comma or quotation mark is missing | Compare the edited lines with the lines around them |
| An article opens as plain text without the site's design, and is missing from its section | Its front matter, the block between the `---` lines, is broken. A common cause is a `"` inside the headline | Write `\"` for each quotation mark inside the headline |
| An article opens, but is not in its section | `category` is misspelled or not in capitals | Copy a value from the [content reference](reference.md#articles-_articlesnumbermd) |
| An article stays at the top of every list | `publish_date` is in the future | Correct the date |
| An article has no edition label | No edition covers its date | Add the edition to `_data/editions.yml` |
| A page number leads to "404" | The section has no file for that page | [Add the next page file](publishing.md#4-check-the-sections-page-count) |
| A photo does not appear | The address is wrong, or the file is not public in S3 | Open the photo's address in a private window |
| A design change does not appear | The browser is using an old style file | Increase the `?v=` number in `_includes/head.html` |
| Jekyll stops with `Bundler::GemNotFound` | Jekyll is reading the `Gemfile` | Set `JEKYLL_NO_BUNDLER_REQUIRE`, as shown in [Start the preview](#start-the-preview) |
