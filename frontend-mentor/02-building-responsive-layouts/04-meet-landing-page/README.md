# Frontend Mentor - Meet landing page solution

This is a solution to the [Meet landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/meet-landing-page-rbTDS6OUR). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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
- See hover states for interactive elements

### Screenshot

![Meet landing page preview](./preview.png)

### Links

- Solution Repository URL: [frontend-mentor/02-building-responsive-layouts/04-meet-landing-page](https://github.com/jaimecalistoparedes/dev-lab/tree/main/frontend-mentor/02-building-responsive-layouts/04-meet-landing-page/starter-code)
- Live Site URL: [Live Demo on GitHub Pages](https://jaimecalistoparedes.github.io/dev-lab/frontend-mentor/02-building-responsive-layouts/04-meet-landing-page/starter-code/)

## My process

### Built with

- Semantic HTML5 markup (`<header>`, `<main>`, `<section>`, `<footer>`, heading hierarchy `<h1>`–`<h2>`)
- CSS custom properties (`:root` variables)
- Flexbox (vertical mobile-first stacking, button groups, and 3-column desktop hero/footer)
- CSS Grid (`2×2` mobile gallery transitioning to `4×1` on tablet/desktop)
- Mobile-first workflow with `@media (min-width: 48rem)` and `@media (min-width: 75rem)`
- Google Fonts (*Red Hat Display*)

### What I learned

1. **Semantic HTML & accessibility details:**
   - Added the missing `<h1>` (*Group Chat for Everyone*) and kept a clean heading hierarchy (`<h2>` for both main content and footer sections instead of skipping to `<h3>`).
   - Used `<a>` instead of `<button>` for *"Download v1.3"* and *"What is it?"* (`href="#feature"`), since they navigate/download rather than trigger in-page UI actions.
   - Added descriptive `alt` text to the four gallery photos, `alt=""` to decorative hero avatars, and `aria-hidden="true"` to the visual `01` and `02` step dividers.

2. **Edge-to-edge layouts & Flexbox width chains (Mistakes I debugged):**
   - **Body padding trap:** Initially placed `padding: 1rem` on `body`, which prevented the hero image and footer background from touching the viewport edges. Moving horizontal padding to inner text containers (`.text-content`, `.footer-text`) solved it.
   - **Width chain & CSS typos:** Learned that a flex child without `width: 100%` (`.combined`) inside a centered flex parent can shrink-wrap or expand to its image's natural width. Also caught a unitless value (`20` instead of `0`) in `padding` that invalidated the rule.

3. **CSS positioning with `::before` for the `01` / `02` step dividers:**
   - Built the numbered circle (`.step-number`) once and reused it for both `01` and `02` (overlapping the footer with `margin-bottom: -1.75rem; z-index: 1;`).
   - Debugged why the vertical `::before` line disappeared or jumped inside the circle: the parent `.step-number` needed `position: relative` while `::before` needed `position: absolute`.

4. **Layered backgrounds, typography & media query gotchas:**
   - Fixed a `linear-gradient` overlay over `image-footer.jpg` after missing the second color stop and the comma before `url(...)`.
   - Caught typography typos (`font-family: 0.75rem` instead of `font-size`, and `font: 2.5rem` shorthand instead of `font-size`).
   - Learned how `box-sizing: border-box` interacts with padding: `padding: 0 2rem` on `.text-content` reduced the available width enough to push the desktop `4rem` `<h1>` onto 3 lines instead of 2.
   - Fixed desktop hero right-image cropping by adding `justify-content: space-between` on `.combined` and aligned the desktop footer with `text-align: left`.

5. **DRY CSS & study-friendly organization:**
   - Grouped shared flex column rules and shared `<h2>` typography across sections, and structured `style.css` using *Outside-In* property order with clear section comments (`/* === ... === */`) so I can review and internalize the architecture later.

### Continued development

- Practice planning Flexbox/Grid containers from Figma Auto Layout trees without adding unnecessary wrapper `<div>`s.
- Build confidence catching CSS syntax errors (unitless values, shorthand properties, missing commas in `background-image`) using browser DevTools.
- Reinforce responsive image strategies (`<picture>` vs toggling desktop/mobile assets) and `calc()` padding patterns for full-bleed backgrounds.

### AI Collaboration

Throughout this challenge, I worked with Gemini acting as a mentor following `AGENTS.md` guidelines:
- **How I used it:** Instead of asking for copy-paste solutions, I built each stage myself (semantic HTML, mobile-first CSS, tablet/desktop media queries) and asked for reviews (`"¿cómo voy?"`) or help whenever I got stuck on a bug.
- **What worked well:** Getting step-by-step explanations of *why* things broke (like `position: relative` vs `absolute` on `::before`, the `box-sizing` width math on `h1`, or missing `justify-content: space-between`), and having my final `style.css` reorganized with clear section headers/comments so I can study and internalize the structure afterward.

## Author

- GitHub - [@jaimecalistoparedes](https://github.com/jaimecalistoparedes)
- Frontend Mentor - [@jaimecalistoparedes](https://www.frontendmentor.io/profile/jaimecalistoparedes)
