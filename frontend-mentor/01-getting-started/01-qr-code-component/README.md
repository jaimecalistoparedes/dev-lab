# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H), completed as the first milestone inside my continuous practice workspace (`dev-lab`).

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

![QR code component preview](./preview.png)

### Links

- Solution Repository URL: [frontend-mentor/01-getting-started/01-qr-code-component](https://github.com/jaimecalistoparedes/dev-lab/tree/main/frontend-mentor/01-getting-started/01-qr-code-component)
- Live Site URL: [Live Demo on GitHub Pages](https://jaimecalistoparedes.github.io/dev-lab/frontend-mentor/01-getting-started/01-qr-code-component/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<h1>`, `<p>`)
- Vanilla CSS3 and Flexbox (`display: flex`, `flex-direction`, `gap`)
- Responsive sizing using `max-width` and `min-height: 100vh`
- Design inspection from Figma (spacing, typography, and shadow specs)
- Google Fonts (*Outfit* typeface)
- Manual Git CLI workflow and GitHub Pages deployment

### What I learned

I approached this project step by step: planning the layout boxes first, writing clean semantic HTML before touching any styles, and then building the CSS from global layout down to fine typography details.

1. **Thinking in boxes and writing semantic HTML:**
   Before styling anything, I broke the card down into logical containers: an outer card wrapper, the QR image placed directly inside (avoiding unnecessary extra wrappers), and a dedicated text container grouping the heading and paragraph. Instead of relying only on generic `<div>` tags, I used `<main>` for the primary page landmark and `<article>` to represent the self-contained card, paired with descriptive `alt` text explaining where the QR code leads.

2. **Understanding the CSS Box Model and `box-sizing: border-box`:**
   When I initially applied the `320px` card width from Figma along with `16px` horizontal padding, I noticed a visual "double padding" effect that made the card wider than intended. I learned that browsers default to `content-box`, which adds padding outside the declared width (`320 + 16 + 16 = 352px`). Switching to `box-sizing: border-box` keeps the outer width locked at `320px` and carves the padding inward, leaving `288px` of inner space where the `width: 100%` image fits naturally without manual math:

   ```css
   .main-container {
     box-sizing: border-box;
     max-width: 320px;
     padding: 16px 16px 40px 16px;
   }

   .qr-code {
     width: 100%;
   }
   ```

3. **Flexible dimensions over fixed heights and widths:**
   I learned why setting a fixed `height` on text cards is risky (content can overflow if a user increases their browser font size) and why `max-width: 320px` allows the card to shrink gracefully on narrow screens. I also practiced choosing between `padding` and `margin` for mobile viewport safety: adding a subtle `16px` horizontal `padding` on the `body` keeps the card from touching screen edges on tiny devices without squeezing it on standard `375px` mobile screens.

4. **Full-screen Flexbox centering and translating Figma Auto Layout:**
   To center the card vertically and horizontally on the `body`, I learned that the body needs both `min-height: 100vh` (so it spans the full viewport height while still being able to grow) and `margin: 0` (to remove the browser's default `8px` margin that caused a scrollbar). Inside the card, I translated Figma's Auto Layout spacing directly using `flex-direction: column` and `gap` (`24px` and `16px`), resetting the default margins on `<h1>` and `<p>` with `margin: 0` so they wouldn't stack on top of the flex gaps.

5. **Manual Git workflow from the terminal:**
   Instead of letting automated tools handle version control, I organized the `dev-lab` repository structure, placed `.gitignore` at the root to filter out macOS `.DS_Store` and `.fig` files, and ran the full Git CLI workflow myself (`git init`, `git status`, `git add .`, `git commit -m`, `git remote add origin`, and `git push -u origin main`) before publishing via GitHub Pages.

### Continued development

- Make `box-sizing: border-box` second nature as part of my base CSS reset on every project.
- Explore relative units (`rem`) vs. `px` for better scalability and accessibility.
- Keep building muscle memory with terminal Git commands across upcoming challenges.

### AI Collaboration

I worked alongside **Gemini** (in Antigravity IDE) using a strict Socratic mentoring setup from the very first prompt, aligned with Frontend Mentor's `AGENTS.md` guidelines:

- **How I used it:** I explicitly asked never to be given code snippets or literal answers, requesting only guiding questions, conceptual analogies, and step-by-step code reviews.
- **What worked well:** Writing 100% of the HTML, CSS, and Git commands myself helped me genuinely understand *why* layout behaviors happened (such as `content-box` vs. `border-box` and default browser margins) rather than copying code without processing it.

## Author

- GitHub - [@jaimecalistoparedes](https://github.com/jaimecalistoparedes)
- Frontend Mentor - [@jaimecalistoparedes](https://www.frontendmentor.io/profile/jaimecalistoparedes)
