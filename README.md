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
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Design preview for the Four card feature section coding challenge](./design/desktop-preview.jpg)

### Links

- Solution URL: [Add solution URL here](https://github.com/velukuberan/four-card-feature-section)
- Live Site URL: [Add live site URL here](https://velukuberan.github.io/four-card-feature-section/)

## My process

### Built with

- Semantic HTML5 markup
- BEM methodology
- CSS custom properties (design tokens)
- Flexbox
- Mobile-first workflow

### What I learned

**BEM with utility classes hybrid approach:**

I combined BEM naming for structural components with utility classes for typography. This keeps the code maintainable while avoiding redundant class definitions.

```html
<article class="four-card__card four-card__card--cyan">
  <div class="four-card__card-body">
    <h2 class="text-preset-3 grey">Supervisor</h2>
    <p class="text-preset-5 light-grey">
      Monitors activity to identify project roadblocks
    </p>
  </div>
  <img
    class="four-card__card-icon"
    src="./images/icon-supervisor.svg"
    alt="Supervisor icon"
  />
</article>
```

**CSS custom properties for design tokens:**

I organized variables into logical groups for colors, spacing, typography, and more. This makes the design system consistent and easy to update.

```css
:root {
  /* Color */
  --color-grey-400: hsl(212, 6%, 44%);
  --color-grey-500: hsl(234, 12%, 34%);
  --color-cyan: hsl(180, 62%, 55%);

  /* Spacing */
  --space-100: 0.5rem;
  --space-200: 1rem;
  --space-300: 1.5rem;
  --space-400: 2rem;
}
```

**Flexbox layout strategy:**

I used a wrapper element for the middle column to achieve the diamond-shaped card layout on desktop while maintaining a simple vertical stack on mobile.

```css
.four-card__content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-400);
}

@media screen and (min-width: 90rem) {
  .four-card__content {
    flex-direction: row;
  }
}
```

### Continued development

- Exploring CSS Grid as an alternative for complex layouts where card groupings change across breakpoints
- Deepening understanding of when to use flexbox vs grid based on layout requirements
- Improving responsive typography with `clamp()` functions

## Author

- Frontend Mentor - [@velukuberan](https://www.frontendmentor.io/profile/velukuberan)
