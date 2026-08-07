# tahirh.github.io

Personal technical blog, built with [Jekyll](https://jekyllrb.com) and the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme, hosted on GitHub Pages.

## Writing a new post

Create a file in `_posts/` named `YYYY-MM-DD-title.md`:

```markdown
---
title: My Post Title
date: 2026-08-07 09:00:00 +0000
categories: [Category, Subcategory]
tags: [tag1, tag2]
---

Post content in Markdown.
```

Push to `main` and GitHub Actions will build and deploy the site automatically.

## Local preview (optional)

Requires Ruby and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://127.0.0.1:4000`.

## One-time repo setup

In GitHub: **Settings → Pages → Build and deployment → Source** must be set to **GitHub Actions** (not "Deploy from a branch") for the included workflow (`.github/workflows/pages-deploy.yml`) to publish the site.

## Theme docs

See the [Chirpy wiki](https://github.com/cotes2020/jekyll-theme-chirpy/wiki) for configuration options (comments, analytics, avatar, favicon, etc.).
