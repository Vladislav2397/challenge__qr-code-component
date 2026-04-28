# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
    - [Screenshot](#screenshot)
    - [Links](#links)
- [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

This project is a single-page layout with a centered card containing a QR code image, a heading, and supporting text on a light blue page background. The footer includes attribution to Frontend Mentor and the developer. The layout uses flexbox so the card stays vertically and horizontally centered on viewports of different heights.

### Screenshot

![preview](./preview.jpg)

### Links

- Solution URL: [Add your solution repository URL](https://github.com)
- Live Site URL: [Add your live demo URL](https://example.com)

## My process

### Built with

- Semantic HTML5 (`<main>`, `<article>`, `<h1>`, `<footer>`)
- CSS custom properties for colors and spacing (`:root`)
- Flexbox for page layout, centering the card, and stacking content inside the card
- A modern CSS reset (`reset.css`) for consistent box sizing and defaults
- [Outfit](https://fonts.google.com/specimen/Outfit) via Google Fonts in the document head; `style.css` also defines local `@font-face` rules for Bold and Regular weights and typography helper classes (`.typo-preset-1`, `.typo-preset-2`)

### What I learned

- Using a **column flex** layout on `body` with `min-height: 100vh` and a growing main area helps keep the **footer at the bottom** while the card stays centered in the remaining space.
- **CSS custom properties** keep design tokens (colors from the style guide, spacing steps) in one place and make the card padding and gaps easier to adjust.
- Structuring the content in an `<article>` with an image and a text **content** block keeps the markup clear and matches the visual grouping of the design.

### Continued development

- Fine-tuning spacing and typography against the design files for pixel-perfect matching.
- Adding a proper focus style for interactive elements if more links or controls are introduced later.

### Useful resources

- [MDN: Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox) – useful for centering and column layouts.
- [Frontend Mentor – QR code component](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H) – challenge brief and assets.

## Author

- Coded by **Vladislav Tregubov** (see `index.html` attribution links).
- Frontend Mentor - [@Vladislav2397](https://www.frontendmentor.io/profile/Vladislav2397)

## Acknowledgments

Thanks to [Frontend Mentor](https://www.frontendmentor.io/) for the challenge brief and design resources.
