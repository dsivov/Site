# Dima (Dan) Sivov — Personal Site

Personal website for **Dima (Dan) Sivov** — independent applied-AI researcher and consultant.

Live at **https://dsivov.github.io/Site/** once GitHub Pages is enabled.

## Contents

- `index.html` — the entire site (self-contained: inline CSS + JS, no build step, no dependencies)
- `.nojekyll` — tells GitHub Pages to serve the files as-is (skips Jekyll processing)

## Enabling GitHub Pages

1. Push this repo to `https://github.com/dsivov/Site`.
2. In the repo: **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then **Save**.
5. The site publishes at `https://dsivov.github.io/Site/` within a minute or two.

## Editing

Everything lives in `index.html`. To change content, edit the relevant section
(`#work`, `#research`, `#background`, `#contact`) and commit. No tooling required.

The site supports light/dark themes automatically and includes a manual theme toggle.
