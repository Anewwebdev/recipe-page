# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-main). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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

Create a single responsive recipe page with semantic HTML and CSS Grid.

### The challenge

Users should be able to:

- View the optimal layout for the page depending on their device's screen size

### Screenshot

Below is the desktop screenshot:

![](./design/recipe-page-desktop-screenshot.jpg)

### Links

- Live Site URL: [](https://anewwebdev.github.io/recipe-page/)

## My process

I started with HTML, organizing the prefilled text into tags: header, footer, main. 
Then I split up the main into sections (prep time, ingredients, instructions, nutrition) and styled each section in a separate CSS file by using classes.
I set the typography first, then colours for each element.
Next I set the grid and flexbox display and media queries for different screen sizes.

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
  
### What I learned

I learned about code organization via comments, CSS Grid/Flexbox, @font-face for typography and hsl for colours as well as setting up/publishing the site on GitHub.

```css
/*Typography*/
@font-face {
    font-family: 'Outfit'; 
    src: url('./assets/fonts/outfit/Outfit-VariableFont_wght.ttf') format('truetype'); 
    font-weight: 100 900; 
    font-style: normal;
}

@font-face {
    font-family: 'YoungSerif'; 
    src: url('./assets/fonts/young-serif/YoungSerif-Regular.ttf') format('truetype'); 
    font-weight: 400; 
    font-style: normal;
}

/*Headings*/
h1 {
    font-family: 'YoungSerif'; 
    font-weight: 600; 
    font-size: 32px;
}

h2 {
    font-family: 'YoungSerif'; 
    font-weight: 600; 
    font-size: 24px;
    color: hsl(14, 45%, 36%);
}

h3 {
    font-family: 'Outfit'; 
    font-weight: 600; 
    font-size: 20px;
    color: hsl(332, 51%, 32%);
}

/*Lists*/
ol {
    font-family: 'Outfit'; 
    font-weight: 700; 
    font-size: 16px; 
    color: hsl(14, 45%, 36%);
}

.prep-card ul {
    color:hsl(332, 51%, 32%);
}

.ingredients ul {
    color: hsl(14, 45%, 36%);
}
```

### Continued development

I would like to practice CSS Grid, selectors, class selectors, media queries and font-face more.

### AI Collaboration

I used Copilot to help with code debugging/errors and improvements as well as explanations for new things like @font-face.

## Author

- Frontend Mentor - [@Anewwebdev](https://www.frontendmentor.io/profile/Anewwebdev)
