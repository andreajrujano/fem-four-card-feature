# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![](./screenshot.png)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

#### Cards are individual pieces of content (`<article>`)

Using generic `<div>` tags for independent, self-contained layout blocks reduces accessibility. Since each feature card represents an isolated tool with its own semantic heading and copy, they should be wrapped in `<article>` elements. This creates clear landmark structures for screen readers.

#### Multi-Row Grid Spanning for Asymmetric Layouts
Instead of nesting complex, brittle Flexbox wrapper divs (like wrapping the middle columns together), CSS Grid can manage the entire asymmetric layout from a single flat DOM tree. Spanning rows allows the left and right cards to remain vertically centered across the grid structure.

```css
@media (min-width: 83.125rem) {
    .card-grid {
        display: grid;
        grid-template-columns: repeat(3, 20rem); 
        grid-template-rows: repeat(2, 15.625rem);    
        gap: 2rem;
    }

    /* Spans across both rows and centers vertically */
    .card--supervisor {
        grid-column: 1;
        grid-row: 1 / span 2;
        align-self: center; 
    }
}
```

#### Media queries in rem units

Converting media query pixels to rem allows your responsive breakpoints to dynamically expand if a user overrides their browser default text scale for accessibility, scaling the viewport requirements inline with the layout's growth.

```css
/* Calculated as 48rem * 16px = 768px */
@media (min-width: 48rem) { ... }

/* Calculated as 83.125rem * 16px = 1330px */
@media (min-width: 83.125rem) { ... }
```

#### Fluid Bounds with `clamp()` and `min()`

Rather than writing multiple media queries to patch header text scaling and width steps, you can use modern CSS math functions to interpolate sizing automatically based on viewport changes.

```css
/* Text fluidly transitions from 1.5rem to 2rem across 375px - 768px viewports */
.hero-header__title {
    font-size: clamp(1.5rem, 1.02rem + 2.04vw, 2rem);
}

/* Card expands up to 85% of mobile screen real estate, capping strictly at 20rem */
.card {
    width: min(85%, 20rem);
}
```

#### Single-Column Tracking Needs Horizontal Alignment

When an element's maximum width stops expanding (max-width: 20rem) while its parent layout container continues to widen, grid items naturally hug the start (left) edge of their cells. Utilize `justify-items: center` at the grid level to keep individual stacked blocks centered.

```css
@media (min-width: 48rem) and (max-width: 83.124rem) {

    .card-grid {
        display: grid;
        ...
        justify-content: center; /* Centers the whole grid on the screen */
    }
```

### Continued development

Work more using CSS grid and fluid layouts.
