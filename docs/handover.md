# Handover

Use this page when you take over the website, or when you pass it on.

**This repository is public.** Never write passwords, recovery codes, or private contact details here. Keep them in the team's private password manager or document.

## If you are new

1. Read the [README](../README.md) and the [architecture page](architecture.md).
2. Get the access listed below.
3. [Preview the site on your computer](development.md#preview-the-site-on-your-computer).
4. Correct a small mistake in an article through a pull request, so that you see the whole process once.
5. Read [current status](#current-status) and choose the next task.

## Accounts and access

Record the owner of each account in the team's private document, not here. Give at least two people access to each one.

| Service | Needed for | What breaks without it |
|---|---|---|
| GitHub, write access | Articles and code | Nobody can publish |
| GitHub, admin access | HTTPS, domain, and people | Nobody can change settings or add maintainers |
| Amazon Web Services | Photos and PDFs in S3 | No new photos. If the account closes, every photo disappears |
| Domain registrar for `snuquill.com` | The web address | If the domain expires, the site goes offline |
| Google Analytics, property `G-ZRK36XV5G8` | Visitor numbers | No statistics |
| Google account that owns the recruiting form | Applications | Nobody can read or close the form |
| snuquill@gmail.com | Contact address on the site | Messages go unanswered |
| YouTube and Instagram | Videos and announcements | No new posts |

## Handover checklist

The outgoing maintainer does these steps with the new one:

- [ ] Add the new maintainer to every service in the table above.
- [ ] Check who pays for AWS and the domain, and when each payment is due.
- [ ] Watch the new maintainer publish one article without help.
- [ ] Watch the new maintainer undo one change by following [the development guide](development.md#undo-a-change).
- [ ] Update [current status](#current-status).
- [ ] Remove people who have left from every service. Do this last.

## Current status

Last updated: December 23, 2026. Change this date whenever you edit this section.

### Work in progress

The site is being improved in phases. Phase 1 is on the branch `phat/phase-1-repairs` and waits for review.

| Phase | Goal | Status |
|---|---|---|
| 1. Repairs | Real links, search and share tags, readable colors, and visible bugs | Built and tested, not yet live |
| 2. Safer publishing | Build with GitHub Actions, and check articles before they go live | Not started |
| 3. Images | Shrink large photos, and set size limits | Not started |
| 4. Reading experience | Visible dates, author pages, related articles, and search | Not started |
| 5. Easier editing | Test a form-based editor with two editors | Not started |

### Known problems

- **Photos are too large.** In December 2026, 94 of the site's 262 images were over 1 MB. Phase 3 covers this.
- **HTTPS is not enforced.** An admin must select **Settings > Pages > Enforce HTTPS**.
- **Author names vary.** For example, "Chae Soomin", "Chae Soo-min", and "Soomin Chae" look like one person. Agree on spellings before building author pages.
- **Three articles load pictures from Google Docs addresses** that may stop working: 157, 158, and 169. Move those pictures to S3.
- **Article 216 has `article_id: 198`.** Nothing on the site reads the field, so readers are not affected.

### Questions for the team

- May staff email addresses stay public?
- Who has access to AWS, the domain registrar, and the recruiting form?
- Which company is the domain registered with, and when does it renew?
- Where is the team's private document with account owners and payment dates? If there is none, create one before the next handover.
- Who reviews and merges Phase 1?
