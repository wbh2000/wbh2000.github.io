# Binghan Wang's academic homepage

A PRISM site for research on deep learning and cardiovascular risk prediction. The pages are built with Next.js and deployed to GitHub Pages.

## Edit the site

- `content/bio.md` is the homepage biography.
- `content/publications.bib` stores the bibliography. Assign the key of a new paper to a group in `content/publications.toml`.
- `content/about.toml` determines the order of the three featured publications.
- `content/cv.md` and `content/projects.toml` supply the CV and project pages.
- `content/config.toml` holds the profile and links.
- `content_zh/` contains the Chinese pages. Both languages share the same bibliography, with optional `title_zh` and `description_zh` fields for Chinese display.

Run `npm ci` and `npm run dev` with Node.js 22 or newer. Run `npm run build` to generate the static site in `out/`. To publish changes, run Deploy PRISM to GitHub Pages in GitHub Actions.

Based on [PRISM](https://github.com/xyjoey/PRISM), distributed under the MIT license.
