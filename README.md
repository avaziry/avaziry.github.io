# Arvin Vaziry — personal website (Jekyll)

A Jekyll site. GitHub Pages builds it for you automatically on every push —
you do **not** need to install anything to publish.

## Publishing on GitHub Pages
1. Put all these files at the **root** of a repo named `yourusername.github.io`.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`. Save.
3. Edit `_config.yml`: set `url:` to `https://yourusername.github.io`.
4. Wait ~1 minute, then visit your site.

## Where things live
```
_config.yml            Site settings (title, url, plugins)
index.html             Home page
writing.html           Writing index (auto-lists posts + external links)
talks.html             Talks (built from _data/talks.yml)
travel.html            Photo gallery (built from _data/travel.yml)
_layouts/              Page templates (default, post)
_includes/             Shared bits (head, nav, footer) — edit nav once here
_posts/                Your essays, as Markdown. One file = one post.
_data/
  publications.yml     Your papers (with optional thumbnail image)
  projects.yml         Current projects
  talks.yml            Talks
  external_writing.yml Articles you wrote elsewhere (Focus blog, etc.)
  travel.yml           Travel photos + captions
assets/
  css/style.css        All styling
  img/hero.jpg         Your hero photo (add this file)
  img/papers/          Paper thumbnails
  img/travel/          Travel photos
  slides/              Talk PDFs
```

## How to add things (no HTML needed)

**A new essay** — create `_posts/2026-08-01-my-title.md`:
```
---
layout: post
title: "My title"
date: 2026-08-01
kind: "Note"
math: true          # only if you use LaTeX
---
Write in Markdown. Math like $x^2$ and $$\int f$$ works.
```
It appears on the Writing page by itself.

**A paper** — add a block in `_data/publications.yml`. For a thumbnail, drop an
image in `assets/img/papers/` and set the `image:` line. Leave it out if none.

**A current project** — add a block in `_data/projects.yml`.

**An external article (Focus blog, etc.)** — add a block in `_data/external_writing.yml`.

**A talk** — add a block in `_data/talks.yml`. For video, upload to YouTube
(set *Unlisted* to keep it private-by-link) and put the video ID in `video:`.
Put slide PDFs in `assets/slides/`.

**A travel photo** — drop the image in `assets/img/travel/` (resize to ~1600px
wide first), then add a block in `_data/travel.yml`.

**Your hero photo** — save it as `assets/img/hero.jpg` (a square crop works best).
Until then a placeholder with your initials shows.

## Getting found on Google
- `jekyll-seo-tag` and `jekyll-sitemap` are already set up.
- After the site is live, add it to **Google Search Console**
  (search.google.com/search-console) and submit `https://yourusername.github.io/sitemap.xml`.
  This is the single biggest thing that speeds up indexing.

## Things to replace before publishing
- `yourusername` in `_config.yml` and the GitHub link on the home page
- The email address (check it's the one you want)
- The Focus blog link in `_data/external_writing.yml`
