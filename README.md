# SunGrid Energy

An engineering-led solar company site for Nigerian homes and businesses — systems explained honestly, a load-first sizing calculator, and a preliminary quote you can actually understand.

[![SunGrid Energy homepage](docs/preview.jpg)](https://sungrid-gamma.vercel.app)

**Live:** https://sungrid-gamma.vercel.app

## Screenshots

### Homepage
![Homepage](./assets/screenshots/homepage.png)

### Sizing calculator
![Sizing calculator](./assets/screenshots/calculator.png)

### Mobile view
![Mobile view](./assets/screenshots/mobile.png)

## The problem

Solar buying in Nigeria is full of guesswork. A homeowner is quoted a system size without anyone asking what appliances they run, how often the grid fails, or how many peak sun hours the site gets. The result is either an undersized system that disappoints or an oversized one that costs too much.

SunGrid approaches the sale from the load side. The site teaches the difference between grid-tied, hybrid and off-grid systems, then walks a visitor through a preliminary sizing exercise: appliances and wattages, backup priorities, location, sun hours and budget. The output is a starting point for a real conversation, clearly labelled as preliminary rather than a final engineering quote.

## What it is

- **Solution and product catalogues** — residential, commercial and industrial systems, plus panels, inverters, batteries and mounting, each with detail pages.
- **Load-first solar calculator** — add appliances (or start from presets), set daily sun hours, choose a system type and see a preliminary array, battery and inverter sizing.
- **Quote request flow** — the calculator result and site details feed a structured enquiry instead of a blank contact form.
- **Project and resource sections** — installed systems, guides and explainers that answer the questions that usually stall a sale.
- **Comparison and FAQ pages** — system types side by side, with the trade-offs written out rather than hidden.
- **Admin dashboard** — enquiries, quotations, customers, products, installations, team and reports in one back office.
- **SEO and sharing** — per-page metadata, sitemap and robots handling, Open Graph images.

## Stack

| Concern | Choice |
| --- | --- |
| Framework | Nuxt 4 (Vue 3, SSR/SSG) |
| Language | TypeScript |
| UI | Nuxt UI components with custom design tokens |
| Validation | Zod schemas shared between forms and API routes |
| Icons | Lucide via `@nuxt/icon` |
| Hosting | Vercel |

Content is typed and kept in `app/data`, so products, solutions and projects can change without touching page components.

## Run it locally

```bash
npm install
npm run dev        # http://localhost:3000
```

| Script | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run generate` | Static generation |
| `npm run preview` | Preview the build |
| `npm run typecheck` | Type checks |
| `npm run lint` | Lint |

## Structure

```
app/
  pages/            # home, solutions, products, projects, calculator, quote, admin
  components/       # marketing sections, calculator fields, dashboard tables
  data/             # systems, products, projects and site content
  composables/      # SEO and shared state
  types/            # domain types
server/             # API handlers for enquiries and quotes
```

## What I'd do next

1. **Turn the calculator into a real quote engine.** Persist each calculation, attach it to the enquiry, and let the office adjust assumptions without re-keying the customer's inputs.
2. **Publish measured performance.** Real installations with generation data would replace marketing claims with evidence and make the case studies far more convincing.
3. **Add an admin audit trail.** Quotes and installations need a record of who changed what, especially once more than one person uses the dashboard.
4. **Automated tests around the sizing maths.** The calculator is the highest-risk part of the product; unit tests for appliance presets, sun hours and edge cases belong in CI.
5. **Performance and accessibility budget in CI.** The imagery is heavy by nature; a Lighthouse budget would stop regressions before they ship.

## License

Application code is MIT. Product photography and brand assets remain the property of their respective owners.
