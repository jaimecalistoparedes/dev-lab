# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm), the fourth and final project of the **Getting Started** path inside my continuous practice workspace (`dev-lab`).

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

![Recipe page preview](./preview.png)

### Links

- Solution Repository URL: [frontend-mentor/01-getting-started/04-recipe-page](https://github.com/jaimecalistoparedes/dev-lab/tree/main/frontend-mentor/01-getting-started/04-recipe-page)
- Live Site URL: [Live Demo on GitHub Pages](https://jaimecalistoparedes.github.io/dev-lab/frontend-mentor/01-getting-started/04-recipe-page/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<header>`, `<section>`, `<ul>`, `<ol>`, `<strong>`, `<hr>`, `<table>`)
- Vanilla CSS3 with custom properties (`:root` variables) for the full color palette and both typefaces
- Flexbox with nested `gap` values translated from Figma Auto Layout
- Mobile adjustments with a `@media (max-width: 37.5rem)` query written on top of a desktop-first stylesheet
- Relative typography units (`rem`) and Google Fonts (*Young Serif* and *Outfit*)
- Outside-In CSS property ordering and stage-by-stage manual Git commits

### What I learned

1. **Structuring a document instead of a card:**
   - The page has real sections, so each block (`preparation`, `ingredients`, `instructions`, `nutrition`) became a `<section>` with its own `<h2>`, while the title and intro live together in a `<header>` inside the `<article>`.
   - Instructions use `<ol>` because the order matters, and ingredients use `<ul>`. The bold lead-in of each step is wrapped in `<strong>` so the emphasis has meaning and not only style.
   - The nutrition values are tabular data, so I used a real `<table>` with `<th scope="row">` for each label instead of stacking boxes.
   - Wrapping all the text in a single `.text-content` container (and leaving the image outside it) made the mobile layout simple, because the photo goes edge to edge while only the text keeps side padding.

2. **Naming classes and deciding where they belong:**
   I put classes on main blocks and relied on descendant selectors (`.preparation h2`) for single children instead of numbered classes like `item1`. I also learned to name by function (`recipe-image`) instead of position (`top-image`), and that a parent and its children should never share the same class name.

3. **CSS custom properties, a modern reset, and cascade by tag selector:**
   - Declaring the eight palette colors and both fonts in `:root` meant I never typed an `hsl()` value twice.
   - Adding `padding: 0` to the universal reset removed the browser's default `40px` on lists, so I gave `ul` and `ol` back an explicit `padding-left` to bring the bullets and numbers inside the layout.
   - A general `section` rule with `gap: 24px` plus a `.preparation` rule that only overrides the gap showed me that a class beats a tag selector, which keeps the CSS short.

4. **Styling lists and tables:**
   - `li::marker` colors the bullets and numbers without touching the HTML (and a stray space before `::marker` silently breaks the selector).
   - `border-collapse: collapse` makes the row lines continuous, and `tr:not(:last-child)` draws a divider under every row except the last. I removed the extra top and bottom spacing of the first and last row by targeting their cells, since `padding` does not apply to the `tr` itself.
   - Matching Figma's `32px` horizontal padding and `16px` gap meant giving `8px` to each side of the column boundary:

   ```css
   th {
     padding-left: 32px;
     padding-right: 8px;
     font-weight: 400;
     text-align: left;
   }

   td {
     padding-right: 32px;
     padding-left: 8px;
     font-weight: 700;
     color: var(--brown-800);
   }
   ```

5. **My first media query:**
   Since the stylesheet is desktop-first, the `@media` block only rewrites what changes on small screens: it removes the page and card padding and the rounded corners so the image reaches the edges, and it gives the text container its own side and bottom padding. Keeping that block at the end of the file lets it win over the base rules.

### Continued development

- Try a mobile-first approach with `min-width` queries, and add the tablet breakpoint that the Figma file includes.
- Use `clamp()` for fluid typography so headings scale smoothly without a breakpoint.
- Add semantic alias tokens on top of the primitive color variables once a project needs more than one theme.

### AI Collaboration

I worked with **Gemini** (in Antigravity IDE) under a strict Socratic mentoring agreement aligned with Frontend Mentor's `AGENTS.md` guidelines:

- **How I used it:** I wrote all the HTML, CSS, and Git commands myself. I used Gemini for conceptual hints, for reading how a selector works (such as `tr:not(:last-child)`), and for code reviews, and I also asked for short lessons on CSS variables and media queries before using them.
- **What worked well:** Comparing Figma measurements with my code line by line, such as finding that the table needed `8px` on each side of the column boundary, made the layout decisions stick better than copying values would have.

## Author

- GitHub - [@jaimecalistoparedes](https://github.com/jaimecalistoparedes)
- Frontend Mentor - [@jaimecalistoparedes](https://www.frontendmentor.io/profile/jaimecalistoparedes)
