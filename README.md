# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./assets/images/social-profile-link-mobile.png)
![](./assets/images/social-profile-link-desktop.png)


### Links

- - Solution URL: [Social links profile solution](https://www.frontendmentor.io/solutions/social-links-profile-with-css-custom-properties-and-link-states-hTR3A2tbOt)
- Live Site URL: [Social Profil Link on Netlify](https://pj-social-links-profile.netlify.app/)
- Repository URL: [Social Profil Link on Github](https://github.com/Erickaml-frontdev/social-links-profile.git)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow
- Local variable font with @font-face


### What I learned

This challenge was my first time organising a whole stylesheet around CSS custom properties: colours, typography, spacing and line-height all live in :root, so changing the design means changing one value.

```css
:root {
  --color-accent: hsl(75, 94%, 57%);
  --color-link-bg: hsl(0, 0%, 20%);
  --space-md: 1.5rem;
}
```
I also learned that interactive styles belong on the element that receives the interaction. My link background, padding and border-radius first sat on the li, so the hover state only covered the text. Moving them to the a with display: block made the whole button clickable and the hover state cover the full link, with a visible :focus-visible state for keyboard users.

### Continued development

I want to keep practising spacing decisions: which element is the parent, when to use gap, and when a targeted margin is clearer. I also want to keep using CSS custom properties in every project from now on.


### Useful resources

- [MDN - Using CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties) - This helped me structure my variables in :root.
- [MDN - @font-face](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@font-face) - This helped me load the local Inter variable font with a weight range.


## Author

- Github - [@Erickaml-frontdev](https://github.com/Erickaml-frontdev)
- Frontend Mentor - [@Erickaml-frontdev](https://www.frontendmentor.io/profile/Erickaml-frontdev)


## Acknowledgments

Thanks to the Scrimba Frontend Developer Career Path for the foundations, and to the Frontend Mentor community for the challenge and feedback. 

