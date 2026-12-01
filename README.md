# devgenius.studio

Website for DevGenius Studio and TESSERA. GitHub Pages builds it with Jekyll from the `main` branch. There is no build step to run yourself.

## Structure

| Path | What it is |
| --- | --- |
| `_config.yml` | Site title, description, URL and support email (`site.email`) |
| `_data/nav.yml` | Main navigation links |
| `_layouts/default.html` | Page shell: background, header, footer |
| `_layouts/legal.html` | Layout for policy pages (auto table of contents, reading progress) |
| `_includes/` | Header, footer, `<head>` tags and logo snippets |
| `assets/css/main.css` | All styles |
| `assets/js/main.js` | Animations and interactions (no dependencies) |
| `index.html`, `games/`, `tessera/`, `about/`, `contact/` | Pages |
| `tessera/privacy/`, `tessera/terms/`, `tessera/delete-account/` | Legal pages |

## Brand images

The site uses these files automatically when they exist, and falls back to built-in versions when they don't:

| File | Used for | Fallback |
| --- | --- | --- |
| `assets/img/dg-logo.png` | Studio "DG" logo (square) | `assets/img/dg-mark.svg` |
| `assets/img/tessera-logo.png` | TESSERA logo (transparent, wide) | Styled text wordmark |
| `assets/img/tessera-character.jpg` | TESSERA key art (square) | Animated CSS voxel cubes |
| `assets/img/og-default.jpg` | Social share preview (1200×630) | No image |

## Adding a page

Create `my-page/index.html` with front matter:

```html
---
title: My Page
nav: about        # optional: which nav item to highlight
description: One-sentence summary for search engines.
---
<section class="page-hero">...</section>
```

## Local preview (optional)

```sh
gem install jekyll -v 3.10.0 kramdown-parser-gfm webrick
jekyll serve
```
