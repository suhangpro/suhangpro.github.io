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

- **Adding a publication/project — full checklist.** Copy an existing `<h4 class="myanchor" id="...">` block (newest entries go at the top of "Research Projects"), then complete every step:
  1. **Teaser image** — save an appropriate teaser to `img/` (prefer downloading the project page's teaser locally over hot-linking), and reference it by local path. Give the `<img>` a meaningful `alt`.
  2. **Unique `id`** — set a new `id` on the `<h4>` (it's the in-page anchor).
  3. **Summary** — a one-sentence description; use the project page's "TL;DR" if it has one.
  4. **Links** — `<a class="btnlink">` entries (project page, arXiv, code, video, paper) — only include links that actually exist.
  5. **Citation** — a `<p class="pub">` line with the full author list, underlining Hang Su's name with `<u>...</u>`, and the venue in `<i>`.
  6. **Dropdown menu** — add a matching `<li class="research-project"><a href="#id">...</a></li>` to the Projects dropdown at the top of the page, in the same order as the section.
  7. **"new" tag** — insert `<img src="img/new.png" height=24px>` between the `<h4>` and its `<a>`. Keep the tag on roughly the latest three works: when adding a new one, **remove the tag from any entry now older than ~6 months**.
  8. **Footer date** — update the "Last Updated: &lt;Month Year&gt;" line in the bottom navbar.
- Most external project links point to `research.nvidia.com/labs/...`, GitHub repos, or arXiv; PAC and SPLATNet are the in-repo exceptions.
- The page is styled around NVIDIA branding (favicon, title); keep new content consistent with the existing entry format rather than introducing new layout patterns.
