SARKARI SUCHNA — EDITOR GUIDE

The article editor is Pages CMS:
https://app.pagescms.org/

Repository:
https://github.com/sarkarisuchna/sarkarisuchna.github.io

IMPORTANT: The website changes in this branch are still under review:
test/connector-write-access

Do not select main until the changes have been reviewed and merged.

Setup:
1. Open https://app.pagescms.org/ and sign in with the GitHub account that owns the repository.
2. Add the repository sarkarisuchna/sarkarisuchna.github.io to Pages CMS.
3. If GitHub asks, install/authorize the Pages CMS GitHub App for this repository.
4. In the Pages CMS project, select branch test/connector-write-access for testing.
5. Open the Articles collection and create a new article.

For every article:
- Enter a clear title and a URL slug using English lowercase letters, numbers and hyphens. The slug becomes the article URL (for example, `example-update`).
- The CMS creates a Jekyll-compatible dated filename automatically; do not rename the file manually.
- Choose the actual publication date and category.
- Add a short summary.
- Add the official government department notice/page URL. Do not publish an unverified claim.
- Upload an image only when you have permission to use it.
- Keep “Publish this article” off while preparing a draft. Turn it on only after checking every fact and link.
- Write the article body in Hindi or English as appropriate.

Publishing:
Pages CMS saves by creating Git commits on the selected branch. A commit to the test branch does NOT update the live website. Review the changes first; only after approval should the changes be merged to main. GitHub Pages then builds the live site.

Security:
Pages CMS access is controlled by GitHub authorization. Never put a password, GitHub token, or secret key in website HTML or JavaScript. Only grant repository access to trusted editors.

Contact page:
The public contact email is sarkarisuchna309@gmail.com. Keep it current and monitor incoming messages.
