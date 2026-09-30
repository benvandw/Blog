# vandw.xyz

Personal website and technical blog by [Ben](https://vandw.xyz).

This repository contains the source for the site, including blog posts, presentations, the HomeLab documentation, the Tinfoil Files series, and a few pages tracking what I'm currently doing.

The site is intentionally small and boring: it is a static [Jekyll](https://jekyllrb.com/) site hosted by [GitHub Pages](https://pages.github.com/).

## What's running

| Component | What it does |
|---|---|
| **Jekyll** | Builds the Markdown content into the website |
| **GitHub Pages** | Builds and hosts the site |
| **GitHub Pages Jekyll plugins** | Provides the RSS feed and sitemap |
| **GitHub repository** | Source of truth for the site's content and configuration |
| **vandw.xyz** | Public domain for the site |
| **CNAME** | Tells GitHub Pages to use `vandw.xyz` |

There is no database, application backend, JavaScript framework, or external CMS behind the site. Most of the site is just Markdown, a small amount of HTML/Liquid, and CSS.

## How the site works

The basic flow is:

```text
Markdown / HTML / CSS
        |
        v
      Jekyll
        |
        v
   GitHub Pages
        |
        v
     vandw.xyz
```

Posts are written as Markdown files in `_posts/`. Jekyll processes those files using the front matter at the top of each file, applies the appropriate layout, and generates the final HTML.

GitHub Pages handles the build and hosting when changes are pushed to the repository.

## Repository structure

```text
.
├── _config.yml              # Jekyll site configuration
├── _layouts/                # HTML templates used by pages and posts
│   ├── default.html
│   └── post.html
├── _posts/                  # Blog posts and presentation write-ups
├── assets/
│   ├── css/
│   │   └── style.css        # Site styling
│   ├── img/                 # Images used by the site
│   └── slides/              # Presentation PDFs
├── tinfoil/
│   └── ...                  # Individual Tinfoil Files
├── index.md                 # Homepage
├── now.md                   # Current projects / interests
├── events.md                # Events and talks I've attended
├── HomeLab.md               # Homelab documentation
├── tinfoil-files.md         # Tinfoil Files index
├── CNAME                    # Custom GitHub Pages domain
└── Gemfile                  # Local Jekyll/GitHub Pages dependencies
```

## Pages

### Home

[`index.md`](index.md) is the main landing page. It contains a short introduction and automatically lists posts from `_posts/`.

### Now

[`now.md`](now.md) is a snapshot of what I'm currently working on.

It follows the idea of a [Now page](https://nownownow.com/about): it is deliberately temporary and should change as projects and priorities change.

### Events

[`events.md`](events.md) is a simple timeline of conferences, talks, security events, and other things I've attended.

### HomeLab

[`HomeLab.md`](HomeLab.md) documents my home infrastructure, including the Proxmox hosts, network, NAS, and home SOC.

This is intentionally more of a living technical notebook than formal documentation.

### Tinfoil Files

[`tinfoil-files.md`](tinfoil-files.md) is the index for the **Tinfoil Files** series.

The idea is to investigate unusual or slightly ridiculous-looking technology/security scenarios and answer:

- Can it actually work?
- How difficult is it in practice?
- Should anyone outside a lab actually care?

Individual investigations live under [`tinfoil/`](tinfoil/).

## Writing a new post

Posts live in `_posts/` and use Jekyll's date-based filename convention:

```text
YYYY-MM-DD-title.md
```

For example:

```text
_posts/2026-10-01-example-post.md
```

A basic post looks like:

```markdown
---
title: "My Example Post"
date: 2026-10-01
---

This is the post content.

## A heading

More Markdown here.
```

The `default` layout is used for normal pages, while posts automatically use `_layouts/post.html`.

### Posts with slides

A post can embed a PDF by adding a `pdf` value to its front matter:

```yaml
---
title: "Example Talk — Talk"
date: 2026-10-01
pdf: /assets/slides/example.pdf
---
```

The PDF should be placed in:

```text
assets/slides/
```

`_layouts/post.html` provides both an embedded PDF viewer and a direct link for devices where the embedded viewer does not work properly.

## Adding images

Site images normally live in:

```text
assets/img/
```

They can then be referenced from Markdown or HTML, for example:

```markdown
![Description](/assets/img/example.png)
```

The site CSS limits images to the available content width so they do not overflow the page.

## Styling

The site is deliberately lightweight. Styling is contained in:

```text
assets/css/style.css
```

The current design uses:

- system fonts
- a narrow reading width
- light/dark mode based on the user's system preference
- a small starfield-style header
- simple timeline styling for the Events page
- responsive images
- embedded PDFs for presentation posts

There is no frontend framework.

## Local development

The repository includes a `Gemfile` using the `github-pages` gem so the local environment can closely match GitHub Pages.

Install the dependencies:

```bash
bundle install
```

Then run Jekyll locally:

```bash
bundle exec jekyll serve
```

The site should then be available at:

```text
http://localhost:4000
```

Jekyll will normally rebuild the site as files change while the server is running.

## Publishing changes

The normal workflow is simply:

```text
Edit files
   ↓
Test locally if needed
   ↓
Commit
   ↓
Push to GitHub
   ↓
GitHub Pages builds the site
   ↓
vandw.xyz updates (usually within 3 mins)
```


## Configuration

The main Jekyll configuration is in [`_config.yml`](_config.yml).

Important settings include:

- site title and description
- `https://vandw.xyz` as the canonical site URL
- Markdown processing with Kramdown
- post permalinks
- RSS feed via `jekyll-feed`
- sitemap via `jekyll-sitemap`
- default layouts for pages and posts

The custom domain is defined in [`CNAME`](CNAME).

## Useful documentation

If something needs changing, these are the main places to look:

- [Jekyll documentation](https://jekyllrb.com/docs/)
- [Jekyll front matter](https://jekyllrb.com/docs/front-matter/)
- [Jekyll posts](https://jekyllrb.com/docs/posts/)
- [Jekyll layouts](https://jekyllrb.com/docs/layouts/)
- [GitHub Pages documentation](https://docs.github.com/en/pages)
- [GitHub Pages + Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll)
- [Kramdown Markdown](https://kramdown.gettalong.org/)
- [Liquid documentation](https://shopify.github.io/liquid/)

## A few things to remember

- **The repository is the source of truth.** There is no CMS to edit separately.
- **`_posts/` is special.** Jekyll uses the filename and front matter to determine how posts are generated.
- **`_layouts/` controls the page structure.** If every post suddenly looks wrong, check the layout before changing individual posts.
- **`assets/css/style.css` controls the site's appearance.**
- **PDFs belong in `assets/slides/`.**
- **The `CNAME` file controls the custom GitHub Pages domain.**
- **`README.md` is excluded from the generated site** via `_config.yml`, so this documentation stays on GitHub rather than appearing as a website page.

## Why this is structured this way

This site is primarily a personal technical notebook.

The goal is to keep publishing friction low: write a Markdown file, add any supporting images or slides, push it, and let GitHub Pages do the rest.

More complicated infrastructure would probably make the site harder to maintain without providing much benefit for what it is currently used for.
