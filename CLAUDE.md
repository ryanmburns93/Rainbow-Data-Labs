# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The marketing site for Rainbow Data Labs (data/ML/AI consulting), served as a static site via GitHub Pages at `rainbowdatalabs.com` (custom domain set via `CNAME`). There is no build system, no package manager, and no CI — every file in the repo is served as-is.

## Development

There is no build/lint/test tooling in this repo. To preview changes, open `index.html` directly in a browser or serve the directory with any static file server (e.g. `python -m http.server`) and browse to it.

Changes pushed to the default branch go live on GitHub Pages at the custom domain.

## Structure

- `index.html` — the single-page site. All copy, section content, and the contact form live directly in this file.
- `rainbow-generator/index.html` — a standalone interactive toy (canvas-based particle "rainbow burst" effect) linked from the main site. Self-contained: its own inline `<style>` and `<script>`, no shared assets.
- `gut-brain-biome/index.html`, `caption-commons/index.html` — case study pages, linked from the project cards in the `#work` section of `index.html`. Each has its own inline demo script.
- `gut-brain-biome/studies.js` — a saved copy of the Gut Brain Biome study data, used only if the live data can't be read. The study grid fetches `_data/studies.csv` from the `main` branch of `ryanmburns93/gut-microbiome-treatment-research-hub`. If that file moves or its columns are renamed, the grid falls back to this copy, so update the address in `gut-brain-biome/index.html`. Don't write study counts into page copy: the hub grows on its own schedule.
- `assets/css/work.css` — hand-written styles for the project cards and case study pages, loaded after `main.css`.
- `assets/css/main.css` — the compiled stylesheet actually loaded by `index.html`. **This is hand/generator-produced output, not hand-authored.**
- `assets/sass/main.scss` and `assets/sass/libs/` — the SCSS source for `main.css`, from the original HTML5 UP "Tessellate" template. There is no Sass build step configured in this repo — if you edit the `.scss`, you must compile it yourself (e.g. `sass assets/sass/main.scss assets/css/main.css`) and verify the compiled `main.css` matches, or edit `main.css` directly for small changes.
- `assets/js/main.js` / `util.js` — template behavior (nav, scrolly effects, breakpoints). `breakpoints.min.js`, `browser.min.js`, `jquery.min.js`, `jquery.scrolly.min.js` are vendored, unmodified third-party libs.
- `images/` — site imagery, including `favicon.svg`.

## The contact form

The contact form in `index.html` (`#contactForm`) is handled entirely client-side via an inline `<script>` at the bottom of the file: on submit, it builds a `mailto:` link (addressed to `rainbowdatalabs@gmail.com`) from the name/email/message fields and navigates to it — there is no backend, form POST endpoint, or third-party form service (the commented-out "Basic Elements" block references the old `method="post" action="#"` template form and Formspree suggestion from the original template README; that block is dead/unused markup kept for reference and is not live). Keep this in mind when touching form behavior — a `405` or submit failure is almost always about `mailto:` handling or the JS handler, not a server route.

## Editing conventions

- The site is a single long `index.html` with named `<section>` blocks (`#header`, `#first`, `#work`, `#second`, `#third`, `#fourth`, `#footer`) navigated via in-page anchor links and `scrolly` smooth-scroll behavior (`assets/js/jquery.scrolly.min.js`). Preserve this section/anchor structure when adding content.
- A large commented-out "Basic Elements" block in `index.html` is leftover template reference markup (paragraph/table/list/form examples from HTML5 UP), not active content — leave it commented unless deliberately restoring/removing it.
