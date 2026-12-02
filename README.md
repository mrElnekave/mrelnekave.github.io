# Yamm Elnekave — Personal Website

An academic personal website built with Astro and Tailwind CSS. Project write-ups
are Markdown files rendered as static pages; inline and display LaTeX math are
supported with remark-math and KaTeX.

## Local development

```sh
npm install
npm run dev
```

Build the static site with `npm run build`.

## Adding a project

Create a Markdown file in `src/content/projects/` with this frontmatter:

```yaml
---
title: Project title
summary: A short description for the project listing.
date: 2026-12-01
tags:
  - Cryptography
repoUrl: https://github.com/username/repository
paperUrl: https://example.com/paper
featured: false
---

Write-up content goes here. Math works inline as `$a^2 + b^2 = c^2$` and in
display blocks using `$$ ... $$`.
```

`repoUrl` and `paperUrl` are optional. Set `featured: true` to show the project
on the home page.

## CV

Place the current CV at `public/cv.pdf`; it will be available at `/cv.pdf`.
Replace the placeholder PDF before publishing your CV.

## Deployment

Pushes to `main` build and deploy the site to GitHub Pages through
`.github/workflows/deploy.yml`. The configured site URL is
`https://mrelnekave.github.io`. In the repository's Pages settings, set the
deployment source to **GitHub Actions**; building the repository directly with
Jekyll fails because it attempts to parse Astro source files.
