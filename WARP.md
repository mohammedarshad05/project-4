# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project overview

Static site using Tailwind CSS v4 with the standalone CLI. No bundler/framework. HTML lives at the repo root, CSS source is in src/input.css, the generated CSS is src/output.css, and assets are in img/.

Pages:
- index.html is the primary page and imports ./src/output.css.
- swiper.html is an isolated demo page that uses the Tailwind CDN directly and is not part of the local CSS build.

## Commands you will commonly use

Prerequisites: Node.js installed. Install dependencies before building.

- Install dependencies (uses package-lock.json):
  - PowerShell:
    - npm ci

- Build CSS once (Tailwind v4 CLI reads @import "tailwindcss" from src/input.css):
  - npx @tailwindcss/cli -i ./src/input.css -o ./src/output.css

- Build and watch for changes during development:
  - npx @tailwindcss/cli -i ./src/input.css -o ./src/output.css --watch

- Serve locally (static file server, optional):
  - Open index.html in your browser directly, or run a simple server such as:
    - npx serve .
    - npx http-server . -p 5173

- Linting: Not configured in this repo.
- Tests: Not configured in this repo.

## High-level architecture and structure

- Tailwind theming and tokens
  - src/input.css declares Tailwind v4 layers and a @theme block that defines the design tokens used throughout the HTML (fonts, brand colors, custom text sizes/line-heights, radii). Examples: --font-poppins, --color-orange-e5, --text-80, --radius-20.
  - A small custom utility class .mobile-container is defined under @layer utilities for consistent page padding.

- Build flow
  - The generated CSS (src/output.css) is produced by running the Tailwind CLI against src/input.css. The input file imports Tailwind with @import "tailwindcss" and sets the theme; no tailwind.config.js is required for v4.
  - index.html links to ./src/output.css. Ensure you run the build at least once before opening the page so classes resolve correctly.

- HTML usage
  - index.html uses Tailwind utility classes and the custom tokens from the @theme block (e.g., text-black-1e, text-orange-e5, text-80). Responsive behavior relies on Tailwind’s default breakpoints (md, lg, xl) applied directly in class attributes.
  - Image assets are referenced from img/ with relative paths. The hero section demonstrates Tailwind’s arbitrary values for background images, e.g., bg-[url('../img/sub-container.png')]. Keep relative paths consistent with the HTML file locations.
  - swiper.html is a standalone example that includes the Tailwind CDN; it doesn’t depend on the local build pipeline.

## Repo-specific notes

- To adjust design tokens (colors, fonts, spacing, custom sizes), edit src/input.css inside the @theme block and rebuild. New tokens defined there become available as utility classes in the HTML.
- If you prefer npm scripts, you can add them to package.json to wrap the CLI commands above (e.g., "build": "@tailwindcss/cli -i ./src/input.css -o ./src/output.css", "dev": "@tailwindcss/cli -i ./src/input.css -o ./src/output.css --watch").
