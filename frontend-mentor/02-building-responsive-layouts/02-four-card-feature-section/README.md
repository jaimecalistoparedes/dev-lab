# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

![Four card feature section preview](./preview.png)

### Links

- Solution Repository URL: [frontend-mentor/02-building-responsive-layouts/02-four-card-feature-section](https://github.com/jaimecalistoparedes/dev-lab/tree/main/frontend-mentor/02-building-responsive-layouts/02-four-card-feature-section)
- Live Site URL: [Live Demo on GitHub Pages](https://jaimecalistoparedes.github.io/dev-lab/frontend-mentor/02-building-responsive-layouts/02-four-card-feature-section/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<header>`, `<article>`, `<span>`)
- CSS custom properties (`:root` variables)
- Flexbox (mobile-first column layout and card internals)
- CSS Grid (`grid-template-columns` and `grid-template-areas` for desktop layout)
- Mobile-first workflow with `@media (min-width: 64rem)`
- Google Fonts (`Poppins`)

### What I learned

1. **Keeping the HTML structure flat and pragmatic:**
   - Used `<main>` directly as the parent of two main children: `<header class="header-container">` and `<div class="content-container">`.
   - Used `<article>` for each of the four feature cards (`Supervisor`, `Team Builder`, `Karma`, `Calculator`), with a single `<h1>` containing a `<span>` (`display: block`) to style the bold second line without breaking heading semantics.
   - Instead of adding an extra wrapper `<div>` inside each card, I kept `<h2>`, `<p>`, and `<img>` as direct flex children and pushed the icon to the bottom-right with `align-self: flex-end` and `margin-top: 2rem`.

2. **Canvas styles on `body` and shared card rules:**
   - Placed global defaults (`font-family`, `background-color`, `min-height: 100vh`, `padding`) on `body`, while `main` handles vertical spacing (`gap`) between the header and the cards.
   - Styled shared card properties (`padding`, `border-radius`, `box-shadow`, `border-top: 0.25rem solid transparent`) on `article`, and only overrode `border-top-color` per card class.

3. **Transitioning to desktop with CSS Grid (`grid-template-areas`):**
   - Built the single-column mobile layout first, then switched `.content-container` to a 3-column × 2-row CSS Grid inside `@media (min-width: 64rem)`.
   - Used `grid-template-areas` (`"supervisor builder calculator" "supervisor karma calculator"`) and `align-self: center` on `.card-supervisor` and `.card-calculator` to achieve the staggered desktop layout cleanly.

### Continued development

In upcoming challenges, I want to keep practicing:
- CSS Grid (`grid-template-areas`, `grid-template-columns`, and responsive grid patterns).
- Recognizing global `body` canvas rules naturally right from the start of each stylesheet.
- Stage-by-stage Git commits as I complete each milestone.

### AI Collaboration

During this challenge, I worked with an AI assistant acting as a **mentor** (following `AGENTS.md` guidelines):
- We went tag by tag from top to bottom without copy-pasting ready-made solutions, using guiding questions and analogies (such as thinking of CSS Grid as a 2D spreadsheet/shelf map).
- This helped me understand `grid-template-areas`, `align-self`, and semantic choices (`<article>` vs `<section>`) much more clearly.

## Author

- Frontend Mentor - [@jaimecalistoparedes](https://www.frontendmentor.io/profile/jaimecalistoparedes)
- GitHub - [@jaimecalistoparedes](https://github.com/jaimecalistoparedes)
