# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-page slide-based CV/resume for Keir Starmer, built as a self-contained HTML file with no external dependencies (except Google Fonts).

## Development

Open `index.html` directly in a browser, or serve locally:

```bash
python3 -m http.server 8000
```

## Architecture

- `index.html` — the entire application: markup, CSS, and JavaScript are all inline
- **Slide system**: 8 slides navigated via arrow keys, scroll wheel, touch swipe, dot navigation, or arrow buttons
- **CSS variables** in `:root` control the colour scheme (light/warm palette with navy primary and gold accent)
- **No build tools** — edit the HTML directly
