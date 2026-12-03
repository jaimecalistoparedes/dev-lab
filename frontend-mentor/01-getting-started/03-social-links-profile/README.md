# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ), built as the third project in the **Getting Started** path inside my continuous practice workspace (`dev-lab`).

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

- See hover and focus states for all interactive elements on the page

### Screenshot

![Social links profile preview](./preview.png)

### Links

- Solution Repository URL: [frontend-mentor/01-getting-started/03-social-links-profile](https://github.com/jaimecalistoparedes/dev-lab/tree/main/frontend-mentor/01-getting-started/03-social-links-profile)
- Live Site URL: [Live Demo on GitHub Pages](https://jaimecalistoparedes.github.io/dev-lab/frontend-mentor/01-getting-started/03-social-links-profile/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<h1>`, `<p>`, `<ul>`, `<li>`, `<a>`)
- Vanilla CSS3 and Flexbox (nested column layouts and Outside-In property ordering)
- Relative typography units (`rem`) paired with Google Fonts (*Inter* typeface)
- Accessible `:hover` and `:focus` interactive states for mouse and keyboard users
- Stage-by-stage manual Git CLI commits (starter files, HTML, CSS, documentation)

### What I learned

1. **Choosing HTML tags by behavior rather than visual appearance:**
   - Visually, the five social profile items look like buttons, which is a classic frontend trap. Because clicking them navigates to external profile pages rather than triggering an in-page action, I structured them as `<a>` elements nested inside an unordered list (`<ul>` > `<li>`).
   - I also kept the heading hierarchy accurate by using `<p>` instead of `<h2>` for `"London, United Kingdom"` (metadata rather than a new section heading), and wrote concise `alt` text (`"Jessica Randall's avatar"`) without redundant words like `"picture"` or `"image"` that screen readers already announce.

2. **Understanding Flexbox shrink-wrapping and full-width clickable links:**
   - Unlike Challenge 02 (where a long paragraph naturally pushed the card out to `max-width: 384px`), every text line in this card is short. Because `body` uses `display: flex`, `<main>` shrank to fit the text until I paired `max-width: 384px` with `width: 100%` on both `main` and `.card` (accounting for `304px` inner content + `40px` horizontal padding on each side under `box-sizing: border-box`).
   - Stretching the five links cleanly across the card taught me how every box in the chain (`card` → `ul` → `li` → `a`) interacts: resetting default `<ul>` left `padding` and bullets, letting `flex-direction: column` stretch `<li>` children naturally instead of constraining them with `align-items: center`, and switching `<a>` from inline to `display: block` so the entire button surface is clickable:

   ```css
   .links-container {
     display: flex;
     flex-direction: column;
     gap: 16px;
     width: 100%;
     padding: 0;
     list-style: none;
   }

   .links {
     display: block;
     padding: 12px;
     font-size: 0.875rem;
     font-weight: 700;
     text-align: center;
     text-decoration: none;
     background-color: hsl(0, 0%, 20%);
     color: white;
     border-radius: 8px;
   }
   ```

3. **Adopting "Outside-In" CSS property ordering and staged Git commits:**
   - Alongside keeping CSS selectors in top-to-bottom DOM order, I started grouping declarations logically inside each rule: **Layout (`display`, Flexbox) → Box Model (`width`, `padding`) → Typography (`font-*`, `text-*`) → Visual (`background-color`, `color`, `border-radius`)**.
   - I also adopted a multi-commit workflow from the terminal, recording clean snapshots at each milestone instead of pushing everything in a single commit at the end.

### Continued development

- Introduce CSS custom properties (`:root` variables) from line 1 on upcoming multi-color challenges.
- Practice responsive spacing adjustments between mobile and desktop viewports (`24px` vs. `40px` card padding) using `@media` queries or `clamp()`.
- Keep applying the 4-layer Outside-In CSS property order naturally while writing styles.

### AI Collaboration

I worked with **Gemini** (in Antigravity IDE) under a strict Socratic mentoring agreement aligned with Frontend Mentor's `AGENTS.md` guidelines:

- **How I used it:** I wrote the HTML, CSS, and terminal Git commands myself while receiving conceptual hints, box-model diagnostics, and accessibility reviews without copy-paste solutions. After finishing the CSS, I also asked for an explanation of industry conventions for ordering CSS properties inside rules.
- **What worked well:** Debugging why the social links initially shrank to their text width made the relationship between Flexbox cross-axis stretching (`align-items`) and `display: block` on anchor tags click permanently.

## Author

- GitHub - [@jaimecalistoparedes](https://github.com/jaimecalistoparedes)
- Frontend Mentor - [@jaimecalistoparedes](https://www.frontendmentor.io/profile/jaimecalistoparedes)
