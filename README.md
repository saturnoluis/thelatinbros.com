# thelatinbros.com

A single-page marketing website for **The Latin Bros**, an authentic Latin
street-food stall in London serving handmade Cubanos, tacos, and burritos. The
site acts as a lightweight digital storefront: it announces the brand, lists the
two market locations and their trading hours, and funnels visitors toward
Instagram, TikTok, email, and Too Good To Go.

**Live site:** [https://thelatinbros.com/](https://thelatinbros.com/)

## Key Features & Visual Design

- **Bold, high-energy brand identity.** A warm orange-to-red gradient backdrop,
  cream accents, and a deep brand red echo the fiery street-food personality of
  the stall.
- **Pure-CSS animation.** The bouncing sugar-skull decorations flanking the logo
  are driven entirely by CSS `@keyframes` — there is no JavaScript anywhere in
  the project.
- **Immersive hero section.** A full-height hero with a parallax-style
  `background-attachment: fixed` image, layered text-shadow, and corner chili
  decorations.
- **Themed location cards.** Two market cards (Maltby Street and Greenwich) with
  animated flame GIFs on their bottom corners, opening hours, directions, and a
  "Open in Maps" action.
- **Interactive menu buttons.** A 3D `perspective` + `rotateY` hover effect that
  makes the "Cuban Sandwiches" and "Burritos and Tacos" buttons tilt outward.
- **Responsive layout.** The footer action hub, hero type, and decorative assets
  scale down through dedicated breakpoints (1920px → 380px) using fluid `dvw`
  and CSS custom properties.
- **Typography.** `Lilita One` for bold, uppercase display type and `Nunito` for
  readable body copy, loaded via Google Fonts.
- **Optimized media.** All photographic assets are pre-compressed to WebP
  (`*.opti.webp`) and icons are inline SVG.

## Tech Stack & Architecture

| Layer                 | Technology                                                      |
| --------------------- | --------------------------------------------------------------- |
| Static Site Generator | [Eleventy (11ty)](https://www.11ty.dev/) v3                      |
| Templating            | Liquid + HTML                                                   |
| Markdown              | markdown-it (with `markdown-it-attrs`)                          |
| CSS                   | Custom CSS with design tokens + [PostCSS](https://postcss.org/) / [cssnano](https://cssnano.co/) |
| JavaScript            | None (all interaction is CSS)                                   |
| Fonts                 | Lilita One (headings), Nunito (body)                            |
| Deployment            | GitHub Pages (`docs/` directory, custom domain)                 |

The CSS is organized around **design tokens** (CSS custom properties defined on
`html`), covering color, typography, spacing, borders, gradients, and image
references. This keeps the palette and sizing consistent across the hero,
cards, footer, and menu sections.

```
├── _content/               # Eleventy source content
│   ├── _data/              # Global data (site metadata, navigation)
│   ├── index.md            # Home page
│   └── 404.md              # 404 page
├── _includes/              # Layouts, CSS, images, and icons
│   ├── layouts/            # main.html, pages/home.html, 404.html
│   ├── css/
│   │   ├── main.css        # All styles (design tokens + components)
│   │   └── icons/          # Inline SVG icons
│   └── images/             # WebP + GIF assets
├── docs/                   # Build output (deployed to GitHub Pages)
├── eleventy.config.js      # 11ty configuration (layouts, passthrough copy)
├── postcss.config.js       # cssnano minification config
├── rm-build.sh             # Cleans docs/ before a rebuild
├── CNAME                   # Custom domain: thelatinbros.com
├── robots.txt              # Crawler rules
└── package.json            # Project manifest + scripts
```

## Deployment & Hosting

The site is hosted on **GitHub Pages** from the committed `docs/` directory.
There is no CI pipeline — the build runs locally and the `docs/` output is
committed and pushed.

1. `npm run build` produces the static site into `docs/` (cleaning it first and
   minifying the CSS with cssnano).
2. `docs/` is committed to the repository.
3. The custom domain `thelatinbros.com` is configured via the root `CNAME` file
   (which 11ty copies into the build output), pointing DNS to GitHub Pages.

## Local Development

```bash
# Install dependencies
npm install

# Start the Eleventy dev server with live reload
npm run dev

# Build the static site and minify CSS into docs/
npm run build

# Serve the built docs/ folder on http://localhost:8080
npm run serve
```

## License

All rights reserved.
