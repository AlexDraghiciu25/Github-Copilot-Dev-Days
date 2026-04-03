# Project Guidelines

## Project Overview

This is an Astro-based web application called "Mona Mayhem" - a GitHub Contribution Battle Arena. It features a retro arcade-themed website that compares GitHub contribution graphs of users. The app uses Astro for static site generation and server-side rendering, with API routes for fetching GitHub data.

## Build and Test

- Install dependencies: `npm install`
- Development server: `npm run dev`
- Build for production: `npm run build`
- Preview production build: `npm run preview`

## Astro Best Practices

- Use `.astro` files for pages and components that need server-side rendering or static generation.
- Place API routes in `src/pages/api/` directory, using file-based routing (e.g., `[username].ts` for dynamic routes).
- Leverage Astro's component system for reusable UI elements.
- Use Astro's built-in image optimization and markdown support where applicable.
- Follow Astro's conventions for layouts, partials, and content collections if expanding the site.