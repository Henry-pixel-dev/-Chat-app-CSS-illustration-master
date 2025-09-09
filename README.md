# Frontend Mentor - Chat app CSS illustration solution

This is a solution to the [Chat app CSS illustration challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/chat-app-css-illustration-O5auMkFqY). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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

- View the optimal layout for the component depending on their device's screen size
- **Bonus**: See the chat interface animate on the initial load


### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://henry-pixel-dev.github.io/-Chat-app-CSS-illustration-master/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow



### What I learned

i learn alot on this particular project gradient's and clip pathng and also the before and after pseudo element,content property this project was an eye opener for me 

To see how you can add code snippets, see below:

```html
 <div class="chat-header__notch">
    <span></span>
  </div>
```
```css
.app::before{
    position: absolute;
    content:"";
    inset: 0;
    background: linear-gradient(to right,hsl(293, 100%, 63%)  0%,hsl(264, 100%, 61%) 50%, white 50%, white 100% );
    z-index:-1;
    clip-path: ellipse(100% 60% at 0% 0%); 
}
```



### Continued development

 i want to deepen my understanding on gradient's and also how to use clip path




## Author


- Frontend Mentor - [@Henry-pixel-dev](https://www.frontendmentor.io/profile/@Henry-pixel-dev)
- Twitter - [@Henry laskid](https://www.twitter.com/@henrylaskid)

**Note: Delete this note and add/remove/edit lines above based on what links you'd like to share.**

## Acknowledgments

well i learnt my BEM from kevin powell's and responsive design from him too

