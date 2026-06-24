# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static personal/academic homepage for Hang Su, served via **GitHub Pages** at the repo root (`suhangpro.github.io`). There is no build step, package manager, or test suite — files are committed and served as-is. Pushing to `master` deploys the site.

To preview locally, serve the directory with any static server (e.g. `python3 -m http.server`) and open `index.html`. Note: `action.php` requires a PHP host and won't run under a plain static server (GitHub Pages does not execute PHP either).

## Structure

- `index.html` — the main homepage and the file edited most often. Single page built on Bootstrap 3 + jQuery (vendored in `css/` and `js/`). Content is organized as `<h4 class="myanchor" id="...">` project entries inside the "Research Projects" / "Earlier Projects" sections.
- `css/styles.css` — custom site styles. Bootstrap is vendored as `css/bootstrap.min.css`; responsive sidebar/layout breakpoints live in an inline `<style>` block at the top of `index.html`.
- `img/` — all images and teasers, one set per project.
- `pac/`, `splatnet/` — self-contained standalone project pages (each with its own `index.html` and CSS), linked from the main page.

## Editing conventions

- **Adding a publication/project:** copy an existing `<h4 class="myanchor" id="...">` block in the relevant section of `index.html`, give it a unique `id` (used as the in-page anchor), and add its teaser image to `img/`.
- **Marking a project as new:** insert `<img src="img/new.png" height=24px>` between the `<h4>` and its `<a>` (see the commented hint near the Research Projects heading).
- Most external project links point to `research.nvidia.com/labs/...`, GitHub repos, or arXiv; PAC and SPLATNet are the in-repo exceptions.
- The page is styled around NVIDIA branding (favicon, title); keep new content consistent with the existing entry format rather than introducing new layout patterns.
