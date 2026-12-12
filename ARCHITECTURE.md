# MilPTCalc Architecture

MilPTCalc (<https://milptcalc.com/>) is a browser-only 2026 U.S. military physical fitness and Waist-to-Height Ratio (WHtR) calculator suite deployed on Cloudflare Workers.

## Design principles

1. **Five decoupled branch engines instead of one generic schema**: Each service branch has structural rules that break a single unified scoring abstraction—Air Force 50/20/15/15 proportional rescaling with no standalone WHtR minimum, Army 500-point General vs. sex-neutral 350-point Combat (`M|C`) with 60/70-pt permanent profile alternate aerobics, Navy 12-tier category averages with High-Performance BCA exemptions, Marine Corps 70-point push-up ceilings and non-rescaled Partial PFT/CFT, and Space Force 60/20/20 myFitness composite math. Keeping each branch in its own typed engine (`src/engines/*.ts`) and normalized dataset (`src/data/<branch>/*.json`) prevents subtle rule leakage while sharing a uniform HUD result contract (`NormalizedScoreResult`).
2. **Primary-source table extraction & structural invariants**: All 9 scoring and Step-2 body-fat datasets were parsed directly from 16 locally archived official `.mil` publications (DAFMAN 36-2905, AFPC PFRA Charts, Army Directives 2025-06/2026-07/2026-13, Scales 250601, DA Form 5500, NAVADMIN 264/25, Navy PRP Guides 1/4/5A, MCO 6100.13A Ch-5, MCO 6110.3A Ch-4, MARADMIN 613/25, MARADMIN 066/26 & 073/26, SPFMAN 36-2905 IC3). Automated structural assertions check row/column completeness and 2D monotonicity across every scoring table and body-fat matrix—surfacing published manual typos (such as DAFMAN Attachment 9 p.92/p.97 and MCO 6100.13A Table 3-7 p.78) that are transparently disclosed to users.
3. **Zero server upload & zero runtime compute**: All calculations, altitude adjustments, Step-2 body-fat lookups, and plain-text scorecard exports run synchronously in the browser. The Cloudflare Worker serves SSR HTML, structured data (`Organization`, `WebSite`, `WebPage`, `WebApplication`, `FAQPage`), `/sitemap.xml`, `/robots.txt`, and `/llms.txt`.
4. **Honest handling of CAC-restricted scales**: Where official raw conversion tables are published solely behind CAC portals (Space Force myFitness §7.1 raw rep charts and Navy Stationary Bike PRIMS calorie formulas), MilPTCalc explicitly surfaces the citation rather than fabricating unofficial point scales.

## Flat 8-page route topology

- `/` — All-branch readiness hub and 2026 cross-service comparison matrix
- `/air-force-pt-calculator` — USAF PFRA (`DAFMAN 36-2905`, `AFPC PFRA Charts`)
- `/army-aft-calculator` — Army AFT + standalone WHtR (`AD 2025-06`, `AD 2026-07`, `Scales 250601`, `AD 2026-13`, `DA Form 5500`)
- `/navy-prt-calculator` — Navy PRT + BCA (`OPNAVINST 6110.1L`, `NAVADMIN 264/25`, `PRP Guides 1, 4 & 5A`)
- `/marine-pft-calculator` — USMC PFT (`MCO 6100.13A Ch-5`, `MARADMIN 613/25`)
- `/marine-cft-calculator` — USMC CFT (`MCO 6100.13A Ch 3`)
- `/space-force-hpa-calculator` — USSF HPA + MESA WHtR (`SPFMAN 36-2905 IC3`)
- `/military-whtr-calculator` — Simultaneous 5-branch WHtR & Step-2 body-fat comparator

## Verification

- **Dataset integrity & engine boundary suites**: Vitest suites verify table completeness, 2D monotonicity, age-bracket cutoffs, altitude tiers, medical exemption proration, Combat Arms toggles, and every branch's exact WHtR rounding/truncation boundary (`0.5499`, `0.550`, `0.52`).
- **End-to-end tests (Playwright)**: Verifies SSR HTML & zero-JS crawlable links across all 8 flat routes, query-free canonicals (`/military-whtr-calculator?branch=army`), interactive scoring & errata disclosures, 375px mobile zero-overflow + full-viewport drawer navigation, and zero console errors.
