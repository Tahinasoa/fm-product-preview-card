# Frontend Mentor - Product preview card component solution

This is my solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [AI collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

**Mobile (375x667)**

![Mobile preview of the product preview card component](./screenshots/375x667.png)

**Desktop (1440x810)**

![Desktop preview of the product preview card component](./screenshots/1440x810.png)

### Links

- Solution URL: [GitHub repository](https://github.com/Tahinasoa/fm-product-preview-card)
- Live Site URL: [GitHub Pages](https://tahinasoa.github.io/fm-product-preview-card)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (`:root` and `var()`)
- Flexbox
- Mobile-first workflow
- The `<picture>` element for responsive images
- The CSS `min()` function for the component width
- The `100dvh` unit for the viewport height

### What I learned

The biggest roadblock was the product image, which wouldn't resize properly on desktop. Here is what I figured out.

**1. `height: 100%` only works if the parent has a defined height.**

My image was inside a `<picture>` element, which is `inline` by default and has no explicit height. The `height: 100%` on the `img` was therefore ignored and behaved like `auto`.

```css
/* Before: didn't work */
@media screen and (min-width: 600px) {
    .product-photo {
        height: 100%;
        width: auto;
    }
}
```

**2. The `<picture>` element needs to become a proper flex item.**

By setting it to `display: block` and giving it `flex: 1`, it stretches to the full height of the card (thanks to `align-items: stretch`, flexbox's default value). Its height is now determined, so the image's `height: 100%` finally works.

**3. `object-fit: cover` fills the space without distorting the image.**

```css
picture {
    display: block;
}

.product-photo {
    display: block;
    width: 100%;
    height: auto;
}

@media screen and (min-width: 600px) {
    article {
        flex-direction: row;
    }

    picture {
        flex: 1;
    }

    .product-photo {
        width: 100%;
        height: 100%;
        object-fit: cover;
    }

    .product-info {
        flex: 1;
    }
}
```

**4. Small pitfalls to avoid**

- `display: block` on both `picture` and `img` removes the small gap under the image caused by inline behavior.
- The HTML `width` and `height` attributes set an aspect ratio that can conflict with `width: auto`.

### AI collaboration

- **Tool used:** Claude.
- **How I used it:** debugging the image resizing issue, then helping me write this README. I used it more as documentation than as a code generator.

## Author

- GitHub - [@Tahinasoa](https://github.com/Tahinasoa)
- Frontend Mentor - [@Tahinasoa](https://www.frontendmentor.io/profile/Tahinasoa)
