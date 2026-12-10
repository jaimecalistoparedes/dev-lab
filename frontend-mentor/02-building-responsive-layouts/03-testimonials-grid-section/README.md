# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Testimonials grid section preview](./preview.png)

### Links

- Solution Repository URL: [frontend-mentor/02-building-responsive-layouts/03-testimonials-grid-section](https://github.com/jaimecalistoparedes/dev-lab/tree/main/frontend-mentor/02-building-responsive-layouts/03-testimonials-grid-section)
- Live Site URL: [Live Demo on GitHub Pages](https://jaimecalistoparedes.github.io/dev-lab/frontend-mentor/02-building-responsive-layouts/03-testimonials-grid-section/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<h1 class="sr-only">`, `<article>`, `<header>`, `<blockquote>`)
- CSS custom properties (`:root` variables)
- Flexbox (mobile-first column layout and card headers)
- CSS Grid (`grid-template-columns: repeat(4, 1fr)` and `grid-template-areas` for desktop layout)
- Mobile-first workflow with `@media (min-width: 64rem)`
- Google Fonts (*Barlow Semi Condensed*)

### What I learned

1. **Semantic HTML & accessibility without a visible title:**
   - Added a visually hidden `<h1 class="sr-only">Testimonials</h1>` right inside `<main>` so screen readers get a proper document heading without affecting the Flexbox or Grid layout.
   - Structured each testimonial as an `<article>` with `<header>` (avatar + `<div>` stacking author name and role), `<h2>` for the bold lead-in, and `<blockquote>` for the full quote.

2. **Understanding `width: 100%` + `max-width` in Flexbox:**
   - Noticed that shorter cards (like Jeanette's) shrank horizontally under `align-items: center` until `article` received `width: 100%` alongside `max-width: 19.0625rem`.

3. **Writing DRY CSS and Outside-In property order:**
   - Grouped shared card styles under `article`, `article header`, `article header img`, `article header div p:last-child`, `article h2`, and `article blockquote` instead of repeating them per card, leaving only unique colors and avatar borders in each card class.

4. **4×2 Desktop Grid with `grid-template-areas`:**
   - Transitioned `.cards-container` inside `@media (min-width: 64rem)` to a 4-column × 2-row CSS Grid (`"daniel daniel jonathan kira" "jeanette patrick patrick kira"`), removed the mobile `max-width: none` on `article`, and added the decorative `bg-pattern-quotation.svg` background on `.daniel-card`.

### Continued development

In upcoming challenges, I want to keep practicing:
- Recognizing shared patterns early so DRY CSS and general-to-specific grouping come naturally.
- Building complex responsive layouts with CSS Grid and Flexbox.
- Maintaining stage-by-stage Git commits throughout each project.

### AI Collaboration

During this challenge, I worked with an AI assistant acting as a **mentor** (following `AGENTS.md` guidelines):
- We built the HTML and CSS step by step, focusing on understanding *why* each property works (such as `.sr-only`, `width: 100%` vs `max-width`, and refactoring repeated selectors into shared `article` rules).

## Author

- Frontend Mentor - [@jaimecalistoparedes](https://www.frontendmentor.io/profile/jaimecalistoparedes)
- GitHub - [@jaimecalistoparedes](https://github.com/jaimecalistoparedes)
