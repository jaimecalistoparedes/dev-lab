# Frontend Mentor - Order summary card solution

This is a solution to the [Order summary card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/order-summary-component-QlPmajDUj). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

- See hover states for interactive elements

### Screenshot

![Order summary card preview](./preview.png)

### Links

- Solution Repository URL: [frontend-mentor/standalone-challenges/order-summary-component-main](https://github.com/jaimecalistoparedes/dev-lab/tree/main/frontend-mentor/standalone-challenges/order-summary-component-main)
- Live Site URL: [Live Demo on GitHub Pages](https://jaimecalistoparedes.github.io/dev-lab/frontend-mentor/standalone-challenges/order-summary-component-main/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<h1>`)
- CSS custom properties (`:root` variables)
- Flexbox (vertical card layout, plan row, and centered button labels)
- Mobile-first workflow with `@media (min-width: 48rem)`
- Google Fonts (*Red Hat Display*)

### What I learned

This challenge was a personal confidence test: after finishing the first two Frontend Mentor paths, I wanted to build an entire HTML + CSS challenge **on my own** from start to finish through trial and error before moving on to JavaScript.

1. **Building independently & internalizing habits:**
   - Structured semantic HTML (`<main>`, `<article class="container">`, single `<h1>`, `alt=""` on decorative illustrations/icons) and linked *Red Hat Display* without step-by-step guidance.
   - Applied DRY CSS from the beginning by grouping shared flex-column and flex-row containers, using `rem` units, `box-sizing: border-box`, and `overflow: hidden` so the hero illustration respects the card's rounded corners.

2. **Mistakes & gaps caught during final review:**
   - **Workflow habit:** I got so deeply focused on solving the layout by trial and error that I forgot to make incremental Git commits per stage (HTML → mobile CSS → desktop media query) and ended up committing everything together at the end.
   - **Responsive & viewport details:** Used `height: 100vh` instead of `min-height: 100vh` on `body`, forgot `max-width` on `.container` for desktop (`28.125rem`), and initially used `px` (`50px`) instead of `rem` (`3.125rem`) on `.btns a`.
   - **CSS typos & naming:** Caught a typo (`font-weight: 0.9375rem` instead of `font-size: 0.9375rem`) and mixed uppercase/lowercase custom property names in `:root` before standardizing everything to lowercase.
   - **Understanding subtle SVG backgrounds:** Learned why `pattern-background-mobile.svg` and `pattern-background-desktop.svg` look like faint/empty shapes when opened alone—they are subtle `#D6E1FF` waves on a transparent background designed to layer over `--blue-100`.

### Continued development

- Remember to commit at each milestone (HTML, mobile CSS, responsive breakpoints) even when deeply focused on debugging.
- Keep practicing layered SVG backgrounds and desktop proportions before moving into the **JavaScript fundamentals** path.

### AI Collaboration

- **Solo-first approach:** I deliberately asked Gemini to stay silent while I built the entire HTML and mobile CSS on my own.
- **Final code review & polish:** Once finished, I requested an honest review of my code. Gemini pointed out the missing `max-width`, `:hover` states, `min-height: 100vh`, and a `font-size` typo, and then helped me apply the SVG wave background, desktop `@media (min-width: 48rem)` adjustments, and lowercase CSS variables.

## Author

- GitHub - [@jaimecalistoparedes](https://github.com/jaimecalistoparedes)
- Frontend Mentor - [@jaimecalistoparedes](https://www.frontendmentor.io/profile/jaimecalistoparedes)
