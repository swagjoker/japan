# Wander Japan

A warm, friendly travel guide for first-time visitors to Japan. It covers where to go, when to visit, what to eat and how to fit in.

**Final Project · Web Design · James Lai**

## Summary

Wander Japan is a 3-page website built with HTML, CSS Grid and Flexbox, plus a few lines of JavaScript for the mobile menu. It was built with the help of an AI coding agent (Claude). Every prompt is recorded in [`PROMPT_LOG.md`](PROMPT_LOG.md), and every finished component is described in [`FEATURES.md`](FEATURES.md).

| Page | What's on it |
|------|--------------|
| **Home** (`index.html`) | Hero banner, six destination cards, the best season to visit, first-trip tips |
| **Where to Go** (`places.html`) | Tokyo, Kyoto, Osaka & Nara, Hiroshima & Miyajima, Himeji and Mount Fuji, plus a 7-day plan |
| **Food & Culture** (`food-culture.html`) | Foods to try, izakaya and hanami, etiquette tips, photo credits |

## Getting Started

1. Download or clone this repository.
2. Open `index.html` in Chrome, Firefox or Safari. No install or build step is needed.
3. To see the phone layout, make the browser window narrow or use your browser's device toolbar.

```
japan/
├── index.html          Home page
├── places.html         Where to Go page
├── food-culture.html   Food & Culture page
├── css/style.css       All styles (colors, layout, responsive rules)
├── js/menu.js          Mobile menu toggle
├── images/             20 photos from Wikimedia Commons
├── PROMPT_LOG.md       Prompts given to the AI agent
├── FEATURES.md         Feature checklist
└── README.md           This file
```

## Full Feature List

- Sticky navigation bar with a Menu button on phones
- Full-width hero photo with a gradient overlay for readable text
- Destination cards in a CSS Grid (1, 2 or 3 columns depending on screen size)
- Seasons strip with color-coded borders
- Zig-zag image and text rows for each destination
- Jump links from the home page to each destination section
- 7-day itinerary timeline
- Food cards and Flexbox etiquette tips with icons
- Call-to-action bands linking the pages together
- Photo credits listing every photographer and license
- Mobile-first responsive design (breakpoints at 768px and 1024px)
- Semantic HTML and descriptive alt text

## Design

- **Colors:** cream `#fdf6ec`, sand `#f6e7d2`, torii red `#d9483b`, matcha green `#6b8f5e` and warm brown `#3a2e2a` for text. The red comes from Japanese torii gates, and the cream and sand keep the site feeling warm and friendly.
- **Typography:** *Zen Maru Gothic* for headings, a soft rounded font made for Japanese and Latin text, and *Nunito* for body text. Both come from Google Fonts.
- **Layout:** CSS Grid for card grids and two-column rows, and Flexbox for the navigation, card contents and tips.

## Credits

All photos are from [Wikimedia Commons](https://commons.wikimedia.org/) under Creative Commons or public domain licenses. Each photographer is credited on the Food & Culture page under **Photo credits**.
