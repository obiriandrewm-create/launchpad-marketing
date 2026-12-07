# Launchpad Marketing Site

Static marketing site for the hackathon platform. Astro 7 + Tailwind v4, with design tokens generated from `design-tokens.json`.

## Stack

| Layer             | Technology                                                        |
| ----------------- | ----------------------------------------------------------------- |
| Framework         | Astro 7 (static output)                                           |
| Styling           | Tailwind v4 (`@theme` mapping to CSS variables)                   |
| Tokens            | `design-tokens.json` → Style Dictionary → `src/styles/tokens.css` |
| Lint / format     | Biome                                                             |
| Visual regression | Playwright + committed PNG baselines                              |
| Accessibility     | axe-core (Playwright)                                             |
| CI/CD             | GitHub Actions                                                    |

The site is fully static: no database, no server runtime, no API routes. Security headers ship in `public/_headers` (Netlify format).

## Getting Started

```bash
npm install
npm run dev        # astro dev
npm run build      # tokens + static build to dist/
npm run preview    # serve dist/
```

## Scripts

```bash
npm run tokens:build   # regenerate src/styles/tokens.css from design-tokens.json
npm run csp:hash       # verify no inline scripts in the built HTML
npm run lint           # biome ci
npm run check          # astro check (types)
npm run visual:baseline # refresh committed visual baselines
npm run visual:check    # compare build against baselines
npm run a11y            # axe-core WCAG 2.1 AA audit
```

## Security

See [docs/security-gates.md](docs/security-gates.md). Headers are declared in `public/_headers`; the built site contains no inline scripts (`script-src 'self'`).

## License

MIT
