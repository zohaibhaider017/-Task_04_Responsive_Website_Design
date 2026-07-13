# Winter Portfolio

A fully responsive clone of the Tooplate **Winter Gallery** template, hand-built with plain HTML5, CSS3 (Flexbox + Grid) and vanilla JavaScript — no frameworks, no build step.

Reference: https://www.tooplate.com/live/2151_winter_gallery

## Structure

```
.
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

## Features

- One-page layout with anchor navigation: Home · Gallery · About · Contact
- Filterable image gallery — All / Landscapes / Decorations / Food / Family
- Scrollspy navigation — the active nav link (and its little snowflake marker) updates as you scroll
- Working contact form (client-side only for now — see note below)
- Three dedicated, hand-tuned breakpoints:
  - **Desktop / Laptop** — 1200px and up
  - **Tablet** — 768px – 1199px
  - **Mobile** — below 768px, with a hamburger menu and single-column gallery

## About the images

All 14 images (1 hero, 12 gallery, 1 about) are real local files in `/images`, matching the reference site's content. The hero background and the "Snowy Pine Forest" gallery tile intentionally reuse the same source photo, same as the reference template does.

| File | Used for | Category |
|---|---|---|
| `hero-forest.jpg` | Hero background (slide 1 of 3) | — |
| `gallery-mountain-night.jpg` | Hero slide 2 · gallery "Mountain Nightfall" | Landscapes |
| `gallery-autumn-road.jpg` | Hero slide 3 · gallery "The Quiet Road" | Landscapes |
| `gallery-pine-forest.jpg` | Snowy Pine Forest | Landscapes |
| `gallery-winter-berries.jpg` | Ornament Detail | Decorations |
| `gallery-holiday-lights.jpg` | Holiday Lights | Decorations |
| `gallery-gift.jpg` | Gift of Giving | Decorations |
| `gallery-hot-cocoa.jpg` | Winter Warmth | Food |
| `gallery-sweet-treats.jpg` | Sweet Treats | Food |
| `gallery-donuts-eggs.jpg` | Morning Donuts | Food |
| `gallery-friends-sunset.jpg` | Friends at Sunset | Family |
| `gallery-campfire.jpg` | Fireside Gathering | Family |
| `gallery-classroom.jpg` | Winter Together | Family |
| `about-palette.jpg` | About section | — |

The hero background now cycles through 3 images every 6 seconds with a crossfade (skips the animation entirely if the visitor's OS has "reduce motion" turned on). Each gallery card reveals a two-line caption (title + category) on hover — on mobile, where there's no hover, captions stay visible all the time instead.

## Running locally

No build tools needed — just open `index.html` in a browser, or serve it:

```bash
npx serve .
```

## Deploying (per the assignment checklist)

**1. Push to GitHub**
```bash
git init
git add .
git commit -m "Winter Portfolio — responsive clone"
git branch -M main
git remote add origin <your-empty-github-repo-url>
git push -u origin main
```

**2a. Deploy on Netlify** — drag the project folder onto https://app.netlify.com/drop, or connect the GitHub repo from your Netlify dashboard for auto-deploys on every push.

**2b. Deploy on Vercel** — run `npx vercel` inside the project folder and follow the prompts, or import the GitHub repo at https://vercel.com/new.

**3.** Submit the GitHub repo link and the live deployment link.

## Note on the contact form

The form currently just shows a confirmation message client-side (see `script.js`) — it isn't wired to a backend. For a real deployment, the easiest no-backend option is a service like [Formspree](https://formspree.io) — point the `<form>`'s `action` at your Formspree endpoint and it'll email submissions to you.
