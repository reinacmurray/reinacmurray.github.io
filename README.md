# reinachanomurray.github.io

Personal site for Reina Chano Murray, built with Jekyll for GitHub Pages.

## Publish

1. Create a repo named `<your-username>.github.io` (gives you `https://<your-username>.github.io`).
   - Using a different repo name? Set `baseurl: "/repo-name"` in `_config.yml`.
2. Upload all of these files to the repo root and push.
3. In the repo, go to **Settings → Pages**, set Source to **Deploy from a branch**, then pick `main` / `(root)`.
4. The site goes live in a minute or two.

## Preview locally (optional)

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Editing

| What | Where |
|---|---|
| Name, email, LinkedIn, nav | `_config.yml` |
| Home page / about me | `index.html` |
| Projects | `_data/projects.yml` (one entry per project; `link:` is optional) |
| Publications & talks | `_data/publications.yml` |
| Resume | `resume.md` |
| CV PDF | `assets/files/Reina-Chano-Murray-CV.pdf` (replace the file and keep the same name) |
| Colors and fonts | `assets/css/style.css` (palette variables at the top) |

## Blog (hidden for now)

The blog page still exists at `/blog/` but isn't in the menu. To show it, add `- title: Blog` / `url: /blog/` under `nav:` in `_config.yml`.

Add a post by creating `_posts/YYYY-MM-DD-title.md`:

```
---
layout: post
title: "My post title"
---
Write in Markdown here.
```

**Prefer Substack?** `blog.html` contains a commented-out Substack embed. Swap it in for the post list and replace `YOURNAME` with your Substack handle.
