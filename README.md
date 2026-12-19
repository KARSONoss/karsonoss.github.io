# MediaBuyingLab public website

Static site (HTML + CSS, no build, no external requests) for GitHub Pages.
Pages: index, features, integrations, privacy, terms, contact.

## Before publishing, replace the placeholders

Search for `[` in the HTML files. Placeholders are highlighted in yellow on the page:

- `[CONTACT EMAIL]` in privacy.html, terms.html, contact.html
- `[OPERATOR NAME / LEGAL ENTITY]` and `[COUNTRY]` in privacy.html, terms.html, contact.html

After replacing, remove the yellow `ph` styling by deleting the `<span class="ph">` wrappers.

## Publish

1. Merge this folder and `.github/workflows/pages.yml` into `main` and push.
2. GitHub repo, Settings, Pages, Source: "GitHub Actions".
3. The site appears at https://karsonoss.github.io/MediaBuyingLab/ (the repository must be public on a free plan).

Only the `site/` folder is published; the rest of the repository is not part of the site.
