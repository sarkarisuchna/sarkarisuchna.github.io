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

### Safe drafting
1. Open Pages CMS and select the **review** branch before creating or editing an article.
2. Keep **Publish this article** OFF while the article is being drafted. Jekyll normally excludes posts with `published: false` from the production site; the home page also explicitly filters them out.
3. Save changes on the `review` branch. Do not save draft work directly to `main`.
4. Review the article text, official source links, images and mobile layout before publishing.
5. When approved, merge the reviewed change into `main`. Only then will it be eligible for the public website.

### Live preview setup (one-time Cloudflare Pages connection)
The GitHub repository currently publishes the production website through GitHub Pages. GitHub Pages does not automatically provide a separate live preview website for each review branch.

To get a browser-based preview:
1. Create a free Cloudflare account and open **Workers & Pages → Create application → Pages → Connect to Git**.
2. Connect the GitHub repository `sarkarisuchna/sarkarisuchna.github.io`.
3. Set the production branch to `main`.
4. For a Jekyll build, use build command `jekyll build` and output directory `_site`. If Cloudflare asks for a Ruby version, select a supported version compatible with the repository's Jekyll setup.
5. In **Settings → Builds & deployments → Branch control**, enable preview deployments for the `review` branch.
6. Save a test article on the `review` branch and open the preview deployment URL shown by Cloudflare.

**Important privacy note:** Cloudflare preview URLs are public by default. Do not put private, personal or confidential information in draft articles. Set up Cloudflare Access protection before sharing previews if you need restricted access.

Cloudflare setup requires signing in to Cloudflare and granting it GitHub repository access; it cannot be completed from the GitHub file editor alone.
