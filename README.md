![Underlay — The Invisible Systems Atlas](./public/social-preview.png)

# Underlay

**The Invisible Systems Atlas**
[View the live site →](https://underlay.pages.dev/)

Underlay is an interactive editorial atlas that makes invisible systems visible. It traces the records, decisions, labor, infrastructure, and long-term consequences hidden beneath ordinary actions.

The first investigation follows what happens after someone clicks **“Buy Now.”**

## The investigation

The experience moves through eight connected layers:

- **00 — Surface:** the familiar storefront interaction
- **01 — Signal:** the request leaving the browser
- **02 — Reconstruction:** the merchant assembling an order record
- **03 — Authorization:** the payment decision
- **04 — Fan-out:** the order splitting into operational workstreams
- **05 — Labor:** data becoming physical instructions
- **06 — Parcel:** the package moving through a delivery network
- **07 — Afterlife:** the transaction persisting through future events

Each chapter uses interactive diagrams and synchronized controls to turn system behavior into an explorable narrative.

## Experience highlights

- Responsive editorial homepage and long-form investigation
- Sticky chapter navigator with active-section tracking
- Interactive records, authorization routes, workstreams, tasks, parcel events, and future states
- Semantic, keyboard-operable controls with visible focus treatment
- Custom design system and self-hosted typography
- Custom metadata, social preview, favicon, and 404 experience
- Static output with no client-side UI framework

## Technology

- [Astro](https://astro.build/)
- TypeScript
- Native JavaScript
- Modern CSS
- Inline SVG
- Self-hosted Instrument Serif, Manrope, and IBM Plex Mono

## Project structure

```text
src/
├── components/
│   ├── foundation/
│   ├── home/
│   └── investigation/
├── layouts/
│   └── BaseLayout.astro
├── pages/
│   ├── investigations/
│   │   └── buy-now/
│   ├── 404.astro
│   └── index.astro
└── styles/
    ├── global.css
    └── tokens.css

public/
├── favicon.svg
└── social-preview.png
```

## Run locally

Install the dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Then open `http://localhost:4321`.

## Quality checks

Run Astro and TypeScript diagnostics:

```bash
npm run check
```

Create the production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

## Accessibility and performance

Underlay includes semantic landmarks, a skip link, keyboard-accessible interactions, visible focus states, responsive navigation, and contrast-tested text.

The investigation uses static generation, self-hosted assets, lightweight native interactions, and deferred rendering for offscreen chapters. Recent local mobile Lighthouse audits reached **100 Accessibility**, **100 Best Practices**, and **100 SEO**. Performance is being measured across repeated runs and will be audited again after deployment.

## Status

Underlay is live at [underlay.pages.dev](https://underlay.pages.dev/).

The homepage, complete “Buy Now” investigation, responsive experience, accessibility pass, production metadata, crawler resources, and custom error page are finished. Future work can expand the atlas with additional investigations.