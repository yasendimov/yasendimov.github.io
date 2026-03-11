# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal portfolio/landing page hosted on GitHub Pages using Jekyll with the `jekyll-theme-minimal` theme.

## Development Commands

```bash
# Install dependencies (requires Ruby and Bundler)
gem install jekyll bundler

# Serve locally with live reload (http://localhost:4000)
jekyll serve

# Build static site to _site/
jekyll build
```

## Architecture

This is a minimal Jekyll static site. Key files:

- `_config.yml` — Jekyll configuration (theme, site settings)
- `index.html` — Main landing page content
- `_site/` — Generated output (not committed, auto-built by GitHub Pages)

Deployment is automatic via GitHub Pages on push to the main branch.
