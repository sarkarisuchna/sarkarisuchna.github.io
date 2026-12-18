# SARKARI SUCHNA — ARTICLE EDITOR GUIDE

## Website
- Live website: https://sarkarisuchna.github.io/
- Article editor: https://app.pagescms.org/
- GitHub repository: https://github.com/sarkarisuchna/sarkarisuchna.github.io

## One-time setup
1. Open https://app.pagescms.org/ in Chrome.
2. Sign in using the GitHub account that has access to the Sarkari Suchna repository.
3. Open the repository `sarkarisuchna/sarkarisuchna.github.io`.
4. Open the **Articles** collection.
5. Before editing, confirm the selected branch. Use a separate branch for drafts/review if you want to check changes before publishing. Changes committed directly to `main` can go live after the GitHub Pages build.

## How to write a new article
1. In Pages CMS, open **Articles** and choose **New article**.
2. **Title:** Write a clear Hindi or English headline.
3. **Date:** Select the publication date.
4. **Slug:** Enter a short English URL name using lowercase letters, numbers and hyphens only. Example: `bihar-police-vacancy-2027`. The article URL will be `https://sarkarisuchna.github.io/bihar-police-vacancy-2027/`.
5. **Category:** Choose the closest category: सरकारी नौकरी, रिजल्ट, एडमिट कार्ड, सरकारी योजना, एडमिशन, बिहार अपडेट, अन्य.
6. **Short summary:** Write 1–3 lines explaining the update.
7. **SEO title / SEO description:** Add a clear search title and a short accurate description. Do not stuff keywords.
8. **Official source URL:** Paste the official government department notification or page. This field is required.
9. **Featured image:** Upload a relevant image you own or are allowed to use. Keep it wide and readable on mobile.
10. **Publish this article:** Leave this OFF while drafting. Turn it ON only after checking facts, dates, eligibility, fees and every link.
11. **Article content:** Write the full article in the rich-text editor. Use headings, short paragraphs, bullet lists, tables and descriptive links. Avoid pasting huge unformatted blocks.
12. Save the article. If you used a review branch, inspect the change and merge it into `main` only after approval.

## Recommended article structure
- Short introduction: what has been announced and by which department.
- Important dates.
- Vacancy / post-wise details.
- Eligibility and age limit.
- Application fee.
- Selection process.
- How to apply (step by step).
- Required documents.
- Official notification and application links.
- FAQ.
- Final reminder to verify the official notification.

## Before publishing — checklist
- [ ] Is the information confirmed on an official government website or notification?
- [ ] Are the recruitment number, number of posts and dates accurate?
- [ ] Are eligibility, fee and selection details supported by the official notice?
- [ ] Do all application and PDF links open correctly?
- [ ] Is the article original, readable and free from spelling mistakes?
- [ ] Is the image authorized for use and readable on a phone?
- [ ] Is the Publish toggle ON only after final review?

## Important
- Do not invent vacancies, deadlines, salaries or eligibility rules.
- If a fact is not confirmed, say so clearly or leave it out.
- Do not copy another website's article or image without permission.
- Never paste a GitHub password, personal access token or secret key into the CMS content or website code.
- A commit to `main` may publish the article after the GitHub Pages build completes. Review carefully before using `main`.

## Help
Public contact email: sarkarisuchna309@gmail.com


## Website owner / Founder profile
- Founder name displayed on the About page: **Karan Singh**.
- Founder designation: **Founder – Sarkari Suchna**.
- The founder's original photo is intended for `assets/uploads/karan-singh-founder.webp`; do not apply AI edits, filters, face changes or retouching. Add the exact original uploaded image bytes before enabling its image element on the public About page.


## Draft review and preview workflow

### 1. Select the review branch in Pages CMS
1. Open https://app.pagescms.org/ and open the Sarkari Suchna repository.
2. Use the repository's branch selector to choose **review**. Pages CMS works on one branch at a time; the selected branch receives every save.
3. Confirm that **review** is selected before creating or editing an article. Do not save draft work to **main**.
4. Create or edit the article and leave **Publish this article** OFF while it is being checked.
5. Save. This creates a commit on **review**, not on the public branch.

### 2. Preview the article
Open the Firebase review website:
https://sarkari-suchna-preview--review-u71pqsrs.web.app

The preview deploys automatically when the **review** branch receives a push. Check the article, official links, images and mobile layout. The current Firebase preview channel is temporary and expires after seven days; a later successful review-branch deployment refreshes the preview URL.

### 3. Make the article public
1. After the preview is approved, open GitHub Pull Requests:
   https://github.com/sarkarisuchna/sarkarisuchna.github.io/pulls
2. Create a pull request with **base: main** and **compare: review**.
3. Check the changed files and article content. Merge only when everything is approved.
4. The production website is built from **main**. After the production deployment/build succeeds, the article becomes public on:
   https://sarkarisuchna.github.io/

### Important branch rule
- **review** = drafting and preview only.
- **main** = public production website.
- Pages CMS saves to whichever branch is selected. The branch is not fixed by `.pages.yml`; always check the branch selector before saving.
- Keep **Publish this article** OFF during drafting. Turn it ON for the final public release if the article should appear on the homepage and public article listings.
- Never merge unreviewed content into **main**.

### Preview hosting
Firebase Hosting preview project: `sarkari-suchna-preview`.
The preview site is deployed by the GitHub Actions workflow `.github/workflows/firebase-preview.yml` whenever **review** receives a push. Preview URLs are public by default, so do not store private or confidential information in draft posts.
