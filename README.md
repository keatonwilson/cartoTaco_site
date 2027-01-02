# CartoTaco — Landing Site

Marketing site for [CartoTaco](https://carto-taco.vercel.app), a curated guide to Tucson's best small, local Mexican restaurants. No algorithms. No sponsored results. Just the spots worth knowing.

## Stack

- [Astro](https://astro.build/) — static site framework
- [Tailwind CSS v4](https://tailwindcss.com/) — utility-first styling via Vite plugin
- Deployed on [Vercel](https://vercel.com/)

## Project Structure

```
/
├── public/
│   ├── favicon.ico
│   ├── no_words.png          # Logo (icon only)
│   ├── color_light_bg.png    # Logo (with background)
│   └── shots/                # App screenshots (captured from the live app)
├── src/
│   ├── pages/
│   │   └── index.astro       # Single-page site
│   ├── lib/
│   │   └── openNow.js        # Live "open right now" count (self-check: node src/lib/openNow.test.mjs)
│   └── styles/
│       └── global.css        # Tailwind config + custom tokens
└── astro.config.mjs
```

## Getting Started

```bash
npm install
npm run dev
```

The dev server runs at `http://localhost:4321`.

## Build

```bash
npm run build    # output to /dist
npm run preview  # preview the build locally
```

## Features

- Dark/light mode toggle (persisted via `localStorage`, flash-free)
- Fully responsive — mobile sticky CTA, desktop nav
- Grain texture overlay throughout
- Live "spots open right now" line, read from the public `sites_complete` view
- Single `.astro` page, no JS framework

## Analytics

Set `PUBLIC_POSTHOG_KEY` in the Cloudflare Pages build variables (the app's PostHog project key). Without it nothing is sent. Events are listed in the app repo, `docs/MONITORING.md`.
