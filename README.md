# Taiwan Explorers

**A structured, verified English travel guide to Taiwan.** Every place has its Chinese name, its nearest station, sourced opening hours and fees, and how to get there, all in one consistent format.

> **About this repository.** Taiwan Explorers' source code is private. This repository documents the product, its architecture and the engineering behind it. A code walkthrough is available on request.

| | |
|---|---|
| **Status** | Being rebuilt from an earlier prototype. Phase 0 (toolchain, CI, local database) is complete; the app is built phase by phase from here |
| **Type** | Content-heavy web app: prerendered guide pages plus interactive tools and accounts |
| **Role** | Solo: product, information architecture, design, engineering, content |
| **Author** | GleamingSeal |

## Contents
- [The problem](#the-problem)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Data model](#data-model)
- [Verified facts by design](#verified-facts-by-design)
- [Rendering and performance](#rendering-and-performance)
- [Security and privacy](#security-and-privacy)
- [Quality and testing](#quality-and-testing)
- [Key decisions](#key-decisions)
- [Roadmap](#roadmap)

## The problem
First-time visitors to Taiwan piece their trip together from scattered sources:

| Source | Strength | Gap |
|---|---|---|
| Official tourism sites | Comprehensive listings | Lists rather than guides, uneven English, weak "how to get there" |
| City sites | Excellent local event coverage | One city only |
| Guidebook sites | Trusted, curated | Thin online pages, little transport detail, updated rarely |
| Independent blogs | Personal depth, good photos | Inconsistent structure, dated posts, heavy ads |
| Booking platforms | Bookable tickets and tours | Sales copy; coverage follows what's for sale |

**What Taiwan Explorers does differently:** one consistent, sourced guide for every place. A place page always answers the same questions in the same spot: what it is, its Chinese name to show a driver, the nearest MRT or rail station, verified hours and fees, and how long to spend there.

**Who it's for, in priority order:**
1. Decide where to go.
2. Work out transport.
3. Know when to go.

These three tasks set the home page order and the end-to-end test flows.

## Features
| Feature | What it does | Phase |
|---|---|---|
| Regions, destinations and attractions | Consistent guide pages with ratings, time needed, Chinese names, station access and nearby places | v1 |
| Essentials | Transport, money, SIM cards, visas and other before-you-go guides | v1 |
| Seasons | Season hubs and dated pages (cherry blossoms, maple leaves, hot springs) with timing from official announcements | v1 |
| Search | Instant, typo-tolerant search that runs in the browser; searching 龍山寺 finds Longshan Temple | v1 |
| Maps | Vector maps on place pages, plus a generated region map of Taiwan's counties | v1 |
| Accounts and saved lists | Magic-link sign-in; save places signed out, synced after sign-in | v1 |
| Train time and fare finder | High-speed rail and rail fares and times between any two stations, from government open data | After launch |
| Trip planner | Day-by-day plans, printable, shareable and saved for offline use | After launch |
| Traveller tips | User-posted tips with moderation and reporting | After launch |
| Grounded AI assistant | Answers only from the site's own pages, cites them, and says "I don't know" otherwise | After launch |

## Tech stack
| Area | Technology |
|---|---|
| Languages | TypeScript (strict), CSS, SQL, MDX |
| Framework | Next.js 16 (App Router, server components), React 19 |
| Data | PostgreSQL with Prisma 7 (Neon in production, Docker locally) |
| Content | MDX for writing, Postgres for facts, joined by slug; Keystatic as a local editor |
| Validation | zod at every boundary |
| Auth | Better Auth with magic links (Resend) |
| Search | Pagefind (static index, runs in the browser) |
| Maps | MapLibre GL JS with OpenFreeMap vector tiles |
| UI | CSS Modules with design tokens, Radix primitives, Inter |
| Media | Cloudflare R2 with an AVIF image pipeline and blurred placeholders |
| Testing | Vitest, Testing Library, Playwright, axe-core, Stryker, Lighthouse CI |
| Code quality | ESLint (strict type-checked), Prettier, dependency-cruiser |
| Infrastructure | Vercel, Neon, Cloudflare R2, GitHub Actions (CI and scheduled jobs), Sentry, Cloudflare Web Analytics |

## Architecture
One Next.js app organised as a **modular monolith**: feature modules with strict layers, no separate API server. A second client or a public API would justify splitting it; until then one app is simpler to run, secure and pay for.

```mermaid
flowchart LR
  V["Visitor"] --> CDN["Vercel CDN<br/>prerendered pages"]
  V --> API["Route handlers<br/>/api/v1/*"]
  CDN -. on-demand revalidation .-> APP
  subgraph APP["Next.js app"]
    API --> SV["Feature services"]
    PG["Pages (server components)"] --> SV
    SV --> RP["Repositories"]
    SV --> CR["Content repository<br/>MDX"]
  end
  RP --> DB[(PostgreSQL)]
  V -. photos .-> R2[(Cloudflare R2)]
  V -. map tiles .-> OFM["OpenFreeMap"]
  GA["GitHub Actions<br/>importers, link checks,<br/>freshness reports"] -- pull requests --> APP
```

### Layers
| Layer | Owns | Must never |
|---|---|---|
| Route (page or handler) | Read params, call one service function, choose the template, set status and metadata | Import the database, hold business rules, fetch its own API |
| Service | Business rules, authorization, combining repositories and content, dropping unverified facts | Read the request or cookies, return HTTP responses, run SQL |
| Repository | Queries for its own feature's tables, transactions | Hold business rules, throw HTTP errors, touch another feature's tables |
| Content repository | Locating, validating and compiling MDX by slug | Be imported by UI or routes directly |
| UI | Rendering data, interaction state | Import server-only code |

The rules are enforced in CI by dependency-cruiser (`no-prisma-outside-repositories`, `no-feature-internals`, `no-server-in-client`, `no-circular` and more), not by convention.

### Feature modules
Every feature (destinations, attractions, essentials, seasons, search, maps, lists, trips, accounts, fares and others) has the same layout:

```
src/features/<feature>/
  contracts.ts            zod schemas and inferred types, shared by browser and server
  server/service.ts       business rules, the only entry point for pages and handlers
  server/repository.ts    database queries for this feature's tables only
  server/mappers.ts       database row to DTO
  ui/                     one component per file, with its CSS Module
  index.ts / server.ts    public client-safe and server-only exports
```

**URL to code in three steps:** the URL segment is the route folder, the route imports one service, and the service's repository sits next to it. The writing for a page lives at the same path under `content/`.

### A page request, traced
```mermaid
sequenceDiagram
  participant B as Build
  participant P as Attraction page
  participant S as Attractions service
  participant R as Repository
  participant C as Content repository
  participant D as PostgreSQL

  B->>S: list published paths
  S->>R: published slugs
  R->>D: select
  Note over B: every published attraction is prerendered
  P->>S: get attraction page
  S->>R: record with hours, fees, station access, sources
  S->>C: compiled MDX body
  S->>R: nearby places (bounding box, then distance sort)
  S->>S: drop any hours or fees without a source
  S-->>P: page DTO
  Note over P: static HTML on the CDN, tagged by record.<br/>An edit revalidates only the pages that use it.
```

### API conventions
- **Contracts:** every input and output is a zod schema in the feature's `contracts.ts`, imported by both browser and server. No types are written twice.
- **One envelope:** `{ data, meta? }` on success, `{ error: { code, message, details?, requestId } }` on failure.
- **Domain errors** (`NotFoundError`, `ForbiddenError`, `ConflictError`, `LimitExceededError`) map to HTTP status codes in one table.
- **Pagination:** keyset cursors only, never offsets.
- **Versioned** under `/api/v1`.
- **Request IDs** flow through handlers, logs, error tracking and error responses.

## Data model
Facts live in Postgres, writing lives in MDX. Every table that holds a fact points to its source.

```mermaid
erDiagram
  REGION ||--o{ DESTINATION : contains
  DESTINATION ||--o{ AREA : "divided into"
  DESTINATION ||--o{ ATTRACTION : has
  ATTRACTION ||--o{ OPENING_HOURS : "open during"
  ATTRACTION ||--o{ FEE : charges
  ATTRACTION ||--o{ ATTRACTION_ACCESS : "reached from"
  STATION ||--o{ ATTRACTION_ACCESS : serves
  LINE ||--o{ STATION : includes
  ATTRACTION }o--o{ THEME : tagged
  ATTRACTION }o--o{ SEASON : "best in"
  SOURCE ||--o{ OPENING_HOURS : verifies
  SOURCE ||--o{ FEE : verifies
  USER ||--o{ LIST_ITEM : saves
  USER ||--o{ TRIP : plans
  TRIP ||--o{ TRIP_DAY : has
  TRIP_DAY ||--o{ TRIP_STOP : has
```

- **Ready for more languages:** names and summaries live in translation tables keyed by locale. English ships first; Chinese can follow without a schema change.
- **Romanization policy:** official English names for cities and stations, Hanyu Pinyin elsewhere, the Chinese name always beside the English, and variant spellings (Danshui, Taibei) stored as search aliases.
- **Slug history:** a redirect table that is never deleted, so links never break.
- **Migrations:** Prisma Migrate only. Destructive changes take two deploys (add, backfill, switch reads, then drop).

## Verified facts by design
Travel sites go stale quietly. Here, verification is enforced by the code:

- **Every fact has provenance.** Hours, fees, closures and station access each carry a source and a verified date. Pages show "Last checked" under them.
- **Unverified facts are left out, not guessed.** A service drops any hours or fees without a cited source and links to the official site instead.
- **Placeholders never ship.** A production build fails if any record is flagged as a placeholder.
- **Freshness has a deadline.** Each kind of fact has a re-verify interval (fees every 6 months, coordinates every 24). A monthly job files a report of stale records, and a build fails if a launch-scope page has a fact older than 12 months.
- **Imports go through review.** Scheduled importers fetch government open data, validate and diff it, then open a pull request. They never write to production directly.
- **The site never calls rate-limited APIs per visitor.** Transit data is imported weekly and served from Postgres.

## Rendering and performance
| Route | Mode | Why |
|---|---|---|
| Guide pages (regions, destinations, attractions, essentials, seasons) | Static at build, revalidated on demand by tag | Content changes rarely; a traffic spike only hits the CDN |
| Current season page | Static, revalidated daily | Fresh during bloom weeks without rebuilds |
| Fare pages between station pairs | Static at build | Landing pages for search |
| Fare finder tool | Static shell, cached API | Interactive, but fares change rarely |
| Search | Static shell, index in the browser | No server cost |
| Planner, trips, account | Dynamic, not indexed | Per-user data |

**Budgets, enforced in CI:**

| Metric | Budget |
|---|---|
| Largest Contentful Paint (mobile, 4G) | ≤ 2.0 s |
| Cumulative Layout Shift | ≤ 0.05 |
| JavaScript per route, first load | ≤ 120 KB gzip (the map library loads only when a map scrolls into view) |
| CSS | ≤ 30 KB gzip |
| Fonts | ≤ 80 KB; Chinese uses system fonts |
| First-view page weight | ≤ 1 MB |

**Running cost:** designed to cost about the price of a domain in year one, on free tiers that pause instead of billing. The cost model covers 1k to 50k visits a month and a viral day, with named upgrade triggers.

## Security and privacy
Every OWASP Top 10 (2021) risk is mapped to a specific control. Highlights:

| Area | Control |
|---|---|
| Access control | Authorization lives in services and is tested; trip IDs are random |
| Injection | Parameterised queries only (raw SQL banned by lint outside reviewed repository functions); zod on every input |
| Auth | Single-use magic links with a 15-minute expiry, rate limited per email and IP; session rotation on sign-in |
| CSRF | SameSite cookies plus an Origin check on every write |
| Headers | Strict CSP, HSTS preload, `frame-ancestors 'none'`, restrictive permissions policy |
| Supply chain | Exact-pinned dependencies, lockfile with `npm ci`, GitHub Actions pinned by commit SHA, audit gates in CI |
| Privacy | Cookieless analytics; logs carry a salted user hash, never emails or IPs; account deletion is immediate; data export as JSON |

The future AI assistant is designed against prompt injection: it retrieves only the site's own reviewed text, never puts user text in the system prompt, has tools disabled, and only renders citations that were actually retrieved. A daily spend cap, rate limits and a kill switch sit in front of it.

## Quality and testing
| Kind | Tool | Scope |
|---|---|---|
| Unit | Vitest | Services, mappers, fare calculation |
| Integration | Vitest + real PostgreSQL | Every repository function; each test runs in a rolled-back transaction |
| Component | Testing Library | Search overlay, save button, menus, planner |
| End to end | Playwright | The top tasks, including sign-in through a test mailbox |
| Accessibility | axe-core | Every page template, zero serious or critical violations |
| Visual | Playwright screenshots | One page per template in Chromium and Firefox at 375, 768, 1280 and 1440 px |
| Content | Custom checker | Frontmatter schemas, required fields, image credits, internal links, orphan pages |
| Mutation | Stryker | Services and fare calculation, 70% target |
| Performance | Lighthouse CI | The budgets above |

**Process:**
- **One phase per branch.** Small conventional commits.
- **Decision records.** Each one lists its options and when to revisit.
- **Code review and a retro** after every phase.
- **CI on every pull request:** typecheck, lint, format, tests and build.

## Key decisions
| Decision | Chosen | Alternatives considered | Why |
|---|---|---|---|
| Architecture | One Next.js app with feature modules and strict layers | Separate API server; monorepo | One app to run and secure; split only when a second client appears |
| Content storage | Postgres for facts, MDX for writing, behind a content repository | A headless CMS | Hand-built data layers are part of the point; the content repository is the swap point to a CMS later |
| Unverified facts | Leave them out and link to the official source | Show best guesses | A wrong opening time costs a traveller a trip; trust is the product |
| Search | Pagefind | Hosted search; database full-text | Zero cost and zero servers at this scale, with filters and Chinese-name matching |
| Maps | MapLibre with OpenFreeMap tiles | Google Maps; Mapbox | No keys to leak, no per-load billing, open data |
| Signature tool | Train time and fare finder | Night market finder; season tracker | Real search demand and a gap no English site fills well |
| Auth | Better Auth with magic links | Auth.js; passwords | No passwords to store, tables in our own database |
| Hosting | Vercel, Neon, Cloudflare R2 | All on Cloudflare; a VPS | Free tiers that fail closed, zero image egress, native Next.js support |
| Styling | CSS Modules and tokens, Radix for hard widgets | Tailwind | A documented design system with tokens as the single source of truth |
| Chinese typography | System fonts | A web font | CJK web fonts weigh megabytes; system fonts cost 0 KB |

## Roadmap
| Stage | Scope | Status |
|---|---|---|
| Phase 0 | Clean rebuild: strict TypeScript, linting, tests, CI, local Postgres | Done |
| Foundation | Skeleton through every layer, data model, content repository, importers and image pipeline | Next |
| Design and shell | Design system, app shell, page templates | Planned |
| v1 content | Northern Taiwan, essentials, seasons, search, SEO, accessibility, accounts | Planned |
| v1 launch | Production infrastructure and launch review | Planned |
| After launch | Traveller tips, fare finder, themes and festivals, itineraries, trip planner, offline, AI assistant | Planned |

## Credits
Designed and built by **GleamingSeal**.

Taiwan Explorers' source code is private and all rights are reserved.
