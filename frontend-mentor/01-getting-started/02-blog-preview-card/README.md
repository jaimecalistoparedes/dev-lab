# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS), built as the second project in my continuous practice workspace (`dev-lab`).

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

![Blog preview card preview](./preview.png)

### Links

- Solution Repository URL: [frontend-mentor/01-getting-started/02-blog-preview-card](https://github.com/jaimecalistoparedes/dev-lab/tree/main/frontend-mentor/01-getting-started/02-blog-preview-card)
- Live Site URL: [Live Demo on GitHub Pages](https://jaimecalistoparedes.github.io/dev-lab/frontend-mentor/01-getting-started/02-blog-preview-card/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<time>`, `<h1>`, `<p>`)
- Vanilla CSS3 and Flexbox (column and row layouts with `gap`)
- Relative typography units (`rem`) for browser accessibility
- Interactive `:hover` and `:focus` states for mouse and keyboard navigation
- Design inspection from Figma (spacing, typography presets, border, and hard offset shadow)
- Google Fonts (*Figtree* typeface)

### What I learned

Building directly on the lessons from my first challenge, I focused on starting with a solid HTML foundation, applying a global CSS reset from the first line, and incorporating community feedback on relative units.

1. **Richer semantic HTML and intentional accessibility:**
   - **Dates and heading hierarchy:** I researched and used `<time datetime="2023-12-21">` to give machine-readable meaning to the publication date. I also learned why the author's name (`Greg Hooper`) belongs in a `<p>` rather than an `<h2>` (since it does not open a new content section), and why nesting `<a class="title" href="#">` inside `<h1>` preserves the document's main heading while making the title genuinely focusable via keyboard (`Tab`).
   - **Decorative vs. informative images:** Unlike the QR code in Challenge 01, the abstract header illustration here is purely decorative, so leaving `alt=""` empty intentionally lets screen readers skip it cleanly while keeping descriptive `alt` text on the author's avatar.

2. **Starting with a clean universal reset (DRY CSS):**
   Setting `box-sizing: border-box` and `margin: 0` on the universal selector (`*`) right at the top eliminated browser default spacing across `body`, headings, and paragraphs in one place without repeating `margin: 0` on individual selectors.

3. **Switching to `rem` units for font sizes:**
   Applying peer review feedback from Challenge 01, I converted Figma's pixel font sizes into `rem` (`0.875rem`, `1rem`, `1.5rem`) using the `px / 16` rule so text respects the user's browser font-size preferences.

4. **Flexbox alignment, hard shadows, and `:hover` / `:focus` states:**
   - Using `align-items: start` on the column flex containers allowed the yellow `.category` pill to hug its text content naturally instead of stretching full width, while `flex-direction: row` with `align-items: center` aligned the avatar and author name horizontally.
   - For the interactive title state, I learned two key CSS lessons: only declaring the property that actually changes inside state rules (`color`), and remembering that comma-separated selectors start fresh so every selector needs its full class prefix:

   ```css
   .title {
     color: hsl(0, 0%, 7%);
     text-decoration: none;
     font-size: 1.5rem;
     font-weight: 800;
   }

   .title:hover,
   .title:focus {
     color: hsl(47, 88%, 63%);
   }
   ```

### Continued development

- Practice responsive typography adjustments between mobile and desktop breakpoints (such as `@media` queries or fluid sizing with `clamp()`).
- Start using CSS custom properties (`:root` variables) once projects grow larger and share repeated design tokens.
- Continue strengthening fluency with semantic HTML elements and terminal Git workflows.

### AI Collaboration

I continued working with **Gemini** (in Antigravity IDE) as a Socratic mentor following Frontend Mentor's `AGENTS.md` principles:

- **How I used it:** All HTML and CSS were written manually by me while using Gemini strictly for conceptual questions, accessibility checks, and code review hints without receiving direct code solutions.
- **What worked well:** Spotting and fixing small bugs myself (such as class name mismatches, `inset` vs. `solid` borders, and missing selector dots after commas) made every CSS rule stick much better.

## Author

- GitHub - [@jaimecalistoparedes](https://github.com/jaimecalistoparedes)
- Frontend Mentor - [@jaimecalistoparedes](https://www.frontendmentor.io/profile/jaimecalistoparedes)
