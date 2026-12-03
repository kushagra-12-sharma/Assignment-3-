# Web Dev I - Lab Assignment 3: Responsive Personal Portfolio (CSS Advanced)

## Description
A one-page responsive portfolio website built on the Lab 2 portfolio. It uses
**Flexbox** (header, hero, about, contact, footer), **CSS Grid** (skills and
projects cards), **mobile-first media queries**, **relative units** (rem, em,
%, vw, vh), **hover effects with transitions and transforms**, and **keyframe
animations** (colour-changing "Full Stack Developer" text, fade-in sections,
hero slide-in and a floating profile image).

Sections: Header, Hero, About, Skills, Projects, Contact, Footer.

## Files
```
index.html        page structure
style.css         all styling, animations and media queries
images/           profile image (replace profile.svg with your own photo)
README.md         this file
```

## How to view the responsive behaviour
1. Open `index.html` in Chrome or Edge.
2. Press `F12` to open DevTools, then `Ctrl + Shift + M` to toggle the device toolbar.
3. Drag the width (or pick a device) and watch the layout change at the breakpoints below.

| Screen | Width tested | What changes |
| --- | --- | --- |
| Mobile | 360px, 390px | Hero text stacks above the image; skills and projects in 1 column |
| Large phone | 600px and up | Skills and projects in 2 columns; footer becomes a row |
| Tablet | 768px | Hero text on the left and image on the right; About and Contact side by side |
| Desktop | 1024px, 1440px | Skills in 4 columns, projects in 3 columns |

Breakpoints used in CSS: `37.5em` (600px), `48em` (768px), `64em` (1024px).

## Customising
Replace "Your Name" in `index.html`, add your photo in `images/`, and update the
project titles, descriptions and GitHub links.
