# MediaBuyingLab public website

Static site (HTML + CSS, no build, no external requests).
Pages: index, features, integrations, privacy, terms, contact.

Live at https://karsonoss.github.io/ from the public repository
KARSONoss/karsonoss.github.io (branch main, GitHub Pages from the root).
That repository holds only the contents of this folder; the MediaBuyingLab
code stays private.

## Placeholders to fill before the TikTok developer application

- `[CONTACT EMAIL]` in privacy.html, terms.html, contact.html
- `[OPERATOR NAME / LEGAL ENTITY]` and `[COUNTRY]` in the same pages

Replace the whole `<span class="ph">[...]</span>` with the plain value.

## Update the live site

Commit changes here, then publish this folder as the root of the public repo:

    git commit-tree <commit>:site -p <current public main> ...
    git push https://github.com/KARSONoss/karsonoss.github.io.git <branch>:main
