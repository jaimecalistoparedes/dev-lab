# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![Product preview card component preview](./preview.png)

### Links

- Solution Repository URL: [frontend-mentor/02-building-responsive-layouts/01-product-preview-card-component](https://github.com/jaimecalistoparedes/dev-lab/tree/main/frontend-mentor/02-building-responsive-layouts/01-product-preview-card-component)
- Live Site URL: [Live Demo on GitHub Pages](https://jaimecalistoparedes.github.io/dev-lab/frontend-mentor/02-building-responsive-layouts/01-product-preview-card-component/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<picture>`)
- CSS custom properties (`:root` variables)
- Flexbox
- Mobile-first workflow with media queries
- Google Fonts (`Montserrat` and `Fraunces`)

### What I learned

I built this challenge step by step, focusing first on semantic HTML structure and then on a **mobile-first** CSS workflow before transitioning to desktop:

1. **Thinking in boxes and semantic structure:**
   - Organized `<article class="card-container">` into two main direct children (the product image and `.content-container`) so switching from a stacked mobile layout to a two-column desktop layout stayed simple.
   - Learned the difference between `<section>` (for thematic blocks with their own heading) and `<div>` (for layout/styling wrappers like `.content-container`, `.text-content`, and `.prices-container`).

2. **Heading hierarchy and accessibility:**
   - Kept a logical heading order using `<h1>` for the main product title (*Gabrielle Essence Eau De Parfum*) and `<p class="category">` with `text-transform: uppercase` for *"Perfume"*, avoiding all-caps in HTML so screen readers read it naturally.
   - Added a descriptive `alt` attribute for the product photo and an empty `alt=""` for the decorative cart icon inside the button.

3. **Mobile-first CSS and desktop transition:**
   - Used CSS custom properties in `:root` for colors and fonts, and `rem` units for typography and breakpoints.
   - Used `overflow: hidden` on `.card-container` so the rounded card corners clip the image cleanly.
   - Applied Flexbox in column (`flex-direction: column` + `gap`) for vertical spacing, and in row for `.prices-container` and `.btn`.
   - Transitioned to desktop with `@media (min-width: 40rem)` by switching `.card-container` to `flex-direction: row` with `align-items: stretch`, splitting `picture` and `.content-container` to `width: 50%`, and using `object-fit: cover` on `.main-picture`.

### Continued development

In upcoming challenges, I want to keep practicing:
- Breaking down designs into boxes naturally from the start.
- Building with a mobile-first workflow and media queries until it becomes second nature.
- Getting comfortable with responsive HTML patterns like `<picture>` and `<source srcset="...">`.

### AI Collaboration

During this challenge, I worked with an AI assistant acting as a **mentor** (following `AGENTS.md` guidelines), without asking for ready-made code:
- I built the HTML and CSS tag by tag, from top to bottom, using guiding questions, analogies, and feedback on my decisions.
- This approach helped me understand the *why* behind each property before writing it.

## Author

- Frontend Mentor - [@jaimecalistoparedes](https://www.frontendmentor.io/profile/jaimecalistoparedes)
- GitHub - [@jaimecalistoparedes](https://github.com/jaimecalistoparedes)
