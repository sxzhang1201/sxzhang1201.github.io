# Shuxin Zhang Personal Website

This is a small Jekyll site for a personal academic CV and portfolio, designed for GitHub Pages.

## Local Preview

Install dependencies:

```bash
bundle install
```

Run the site locally:

```bash
bundle exec jekyll serve
```

Then open <http://localhost:4000>.

## Content

- `data/cv.json` contains the structured CV data.
- `index.md` renders the homepage.
- `cv.md` renders the CV page at `/cv/`.
- `assets/css/main.css` controls the visual style.

## Deploy To GitHub Pages

1. Create a GitHub repository, for example `sxzhang1201.github.io`.
2. Push this folder to the repository's `main` branch.
3. In GitHub, go to repository settings, then Pages.
4. Set the source to GitHub Actions.
5. Push to `main`; the workflow in `.github/workflows/pages.yml` will build and publish the site.
