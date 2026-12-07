# Security Gates — Launchpad Marketing Site

The site is fully static (Astro static output). Request-time security is enforced by
the hosting CDN through `public/_headers`; there is no server middleware and no
database.

## Headers (`public/_headers`)

| Control                      | Value                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------ |
| Content-Security-Policy      | `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; ...` |
| Strict-Transport-Security    | `max-age=31536000; includeSubDomains; preload`                                 |
| Cross-Origin-Opener-Policy   | `same-origin`                                                                  |
| Cross-Origin-Embedder-Policy | `credentialless`                                                               |
| Cross-Origin-Resource-Policy | `cross-origin`                                                                 |
| X-Content-Type-Options       | `nosniff`                                                                      |
| X-Frame-Options              | `DENY`                                                                         |
| Referrer-Policy              | `strict-origin-when-cross-origin`                                              |
| Permissions-Policy           | camera, microphone, geolocation, payment disabled                              |

`style-src` allows `'unsafe-inline'` because Astro inlines small stylesheets
(`build.inlineStylesheets: 'auto'`). Scripts stay strict: `script-src 'self'` with no
inline scripts. Verify with:

```bash
npm run build
npm run csp:hash   # scans dist/index.html for inline <script> blocks
```

## CI Gates

| Gate                        | Command                        | Runs            |
| --------------------------- | ------------------------------ | --------------- |
| Lint + format + imports     | `npm run lint` (biome ci)      | every push / PR |
| Types                       | `npm run check` (astro check)  | every push / PR |
| Build                       | `npm run build`                | every push / PR |
| Visual regression           | `npm run visual:check`         | PRs             |
| Accessibility (WCAG 2.1 AA) | `npm run a11y`                 | PRs             |
| Dependency audit            | `npm audit --audit-level=high` | every push / PR |
| Filesystem scan             | Trivy (SARIF → code scanning)  | every push / PR |

## Not present

- No database, no ORM, no server middleware.
- No authentication surface: the site is public and static.
- No analytics or third-party scripts.
