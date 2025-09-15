# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Frontend Mentor - Product preview card component solution](#frontend-mentor---product-preview-card-component-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built **with**](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [Useful resources](#useful-resources)
  - [Author](#author)
  - [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![DESKTOP-VIEW](image-2.png)
![MOBILE-VIEW](image-3.png)

### Links

- Solution URL: [VIEW THE SOURCE CODE](https://github.com/jidoG8/PRODUCT-PREVIEW-CARD.git)
- Live Site URL: [VIEW A LIVE PREVIEW OF THE PROJECT](https://jidog8.github.io/PRODUCT-PREVIEW-CARD/)

## My process

### Built **with**

- Semantic HTML5 markup
- CSS custom properties
- CSS Grid

### What I learned

I learned how to include and style two images for desktop and mobile view in CSS and HTML.

**HERE IS SOME CODE IM PROUD OF**

```html
<img src="./images/image-product-desktop.jpg" alt="" class="desktop-image" />
<img src="./images/image-product-mobile.jpg" alt="" class="mobile-image" />
```

```css
@media (min-width: 480px) {
	.parent {
		grid-template-columns: 1fr 1fr;
		max-width: 600px;
	}

	.parent img {
		height: 100%;
	}
	.parent img.mobile-image {
		display: none;
	}
}

@media (max-width: 480px) {
	.parent img.desktop-image {
		display: none;
	}

	.parent img.mobile-image {
		display: block;
		object-fit: cover;
		height: auto;
		width: 100%;
		max-inline-size: 100%;
		object-position: center;
		aspect-ratio: auto;
	}

	.parent {
		width: 100%;
		place-items: stretch;
	}
}
```

### Continued development

I want to work on more projects that require responsive and and different features for mobile and desktop version respectively.

### Useful resources

- [Responsive Image](https://web.dev/learn/design/responsive-images) - This resource has helped me learn how to include style images to be responsive in desktop version.
- [Youtube: Solaiman Hakkani](https://www.youtube.com/watch?v=TH2j0EgTtrE) - This resource has shown me how to include to different images one for desktop view and mobile view Respectively.

## Author

- Frontend Mentor - [@jidoG8](https://www.frontendmentor.io/profile/jidoG8)
- Twitter - [@OjjaC1253](https://x.com/OjjaC1253)
- LinkedIn - [@ojja-caesar](https://www.linkedin.com/in/ojja-caesar-134980345/)

## Acknowledgments

I would like to acknowledge the wisdom and insights obtained from the - [Responsive Image](https://web.dev/learn/design/responsive-images) and [Youtube: Solaiman Hakkani](https://www.youtube.com/watch?v=TH2j0EgTtrE). They have helped me up my knowldege in regards to responsive design and Image styles in both Desktop and mobile view.🙏🏿😊
