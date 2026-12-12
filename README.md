<div align="center">
  <img src="assets/logo.png" alt="MilPTCalc" width="92" height="92" />
  <h1>MilPTCalc</h1>
  <p><strong>2026 U.S. Military PT &amp; Waist-to-Height Ratio (WHtR) calculators across all 5 branches. Runs 100% in your browser.</strong></p>
  <p>
    <a href="https://milptcalc.com/">All-Branch Hub</a> ·
    <a href="https://milptcalc.com/air-force-pt-calculator">Air Force PFRA</a> ·
    <a href="https://milptcalc.com/army-aft-calculator">Army AFT</a> ·
    <a href="https://milptcalc.com/navy-prt-calculator">Navy PRT/BCA</a> ·
    <a href="https://milptcalc.com/marine-pft-calculator">USMC PFT</a> ·
    <a href="https://milptcalc.com/marine-cft-calculator">USMC CFT</a> ·
    <a href="https://milptcalc.com/space-force-hpa-calculator">Space Force HPA</a> ·
    <a href="https://milptcalc.com/military-whtr-calculator">5-Branch WHtR</a>
  </p>
  <p>
    <img alt="16 Official .mil Publications" src="https://img.shields.io/badge/sources-16%20official%20.mil%20manuals-1D3557" />
    <img alt="Browser-Only Zero Upload" src="https://img.shields.io/badge/runtime-100%25%20browser--only-0F766E" />
    <img alt="2026 DoD Standards" src="https://img.shields.io/badge/standards-2026%20all%205%20branches-B8860B" />
  </p>
</div>

**MilPTCalc** is a free, browser-based U.S. military physical fitness and Waist-to-Height Ratio (WHtR) calculator suite covering **2026 Air Force PFRA, Army AFT, Navy PRT/BCA, Marine Corps PFT/CFT, and Space Force HPA** regulations—built directly from 16 official `.mil` publications with zero sign-up and zero server upload.

Each branch runs on its own decoupled TypeScript scoring engine so service-specific edge cases (altitude thresholds, medical exemption proration, Combat Arms sex-neutral scales, and divergent WHtR rounding/truncation rules) are modeled faithfully rather than flattened into a lowest-common-denominator formula.

## Live calculators

| Calculator | Regulation & key 2026 scope |
| --- | --- |
| [2026 Military PT & WHtR Hub](https://milptcalc.com/) | Fast branch switcher and side-by-side 2026 fitness & WHtR rule matrix across all five U.S. military branches. |
| [Air Force PT Test Calculator (2026 PFRA)](https://milptcalc.com/air-force-pt-calculator) | DAFMAN 36-2905 (eff. 1 Sep 2026): 50/20/15/15 composite, 2-mile run, 20m HAMR, 2km walk, HRPU, CLRC, plank, rib–iliac WHtR, 4-group altitude ≥5,250 ft, and Tier 2 BFA. |
| [Army AFT Calculator (2026 Standards)](https://milptcalc.com/army-aft-calculator) | AD 2025-06, AD 2026-07 (24 Combat Specialties), Scales 250601 & AD 2026-13 / DA Form 5500: General (300) vs. Combat (350 M\|C), alternate aerobics, permanent profile 70-pt rule, and standalone WHtR `< 0.550`. |
| [Navy PRT & BCA Calculator (CY2026)](https://milptcalc.com/navy-prt-calculator) | OPNAVINST 6110.1L, NAVADMIN 264/25 & PRP Guides 1, 4 & 5A: 11 age brackets, Non-Combat ≥45 vs. Combat Arms ≥70, >5,000 ft Table 4-2, Step-1 `≤0.5499`, Step-2 `(H−W)×Wt`, and Guide-1 §1.8 High-Performance BCA Exemption. |
| [Marine Corps PFT Calculator (2026)](https://milptcalc.com/marine-pft-calculator) | MCO 6100.13A Ch-5 & MARADMIN 613/25: Pull-ups (60-pt female min) vs. 70-pt capped push-ups, neutral plank, 3-mile run / 5,000m row at ≥4,500 ft, Partial PFT, and 32 Combat Arms PMOS ≥210 Male scale. |
| [Marine Corps CFT Calculator (2026)](https://milptcalc.com/marine-cft-calculator) | MCO 6100.13A Ch 3: 880-yd MTC, 30-lb Ammo Lift, 300-yd MANUF with dummy grenade `−5s / +5s` toggle, ≥4,500 ft Tables 3-6 & 3-7, and Partial CFT. |
| [Space Force HPA Calculator (2026)](https://milptcalc.com/space-force-hpa-calculator) | SPFMAN 36-2905 IC3: 60/20/20 composite & Partial HPA rescaling from myFitness component points (§7.1 CAC-restricted disclosure), ≥5,250 ft altitude, 2.0 km walk, and birth-month MESA WHtR / Tier 2 BFA (`≤26.0% / ≤36.0%`). |
| [Military WHtR Calculator (All 5 Branches)](https://milptcalc.com/military-whtr-calculator) | Single-input 5-branch WHtR comparator with rib–iliac vs. navel measurement-site alerts, exact branch rounding/truncation, and 3 official Step-2 body-fat lookup engines plus the Army no-Step-2 rule. |

## Why a dedicated 2026 military PT workbench

General calculator directories like Omni Calculator, Inch Calculator, or Calculator.net are handy for quick math, but military physical readiness assessments changed sharply across all five branches in 2026—and edge cases determine pass/fail outcomes:

- **Five incompatible WHtR formulas** — Entering `70.0"` height and `38.5"` waist (`0.5500`) fails Army ABCP outright (`≥0.550`, no Step-2, 465-pt exemption rescinded), passes Navy via Step-2 `(Height − Waist) × Weight`, triggers USMC Step-2 under `≤0.52`, and requires a rib–iliac crest midpoint measurement (not the navel) under Air Force DAFMAN 36-2905.
- **Branch-specific altitude & medical exemptions** — USMC adjusts at `≥4,500 ft` (excluding Ammo Lift), Navy adjusts at `>5,000 ft`, and USAF/USSF use 4 altitude groups starting at `5,250 ft`. Air Force & Space Force proportionally rescale partial scores (`earned / possible × 100`), whereas USMC Partial PFT/CFT never rescales to 300.
- **Published manual errata disclosed transparently** — Where official `.mil` PDFs contain printing errors (such as DAFMAN 36-2905 Attachment 9 p.92/p.97 or MCO 6100.13A Table 3-7 p.78), MilPTCalc documents the exact page and regulatory resolution right on the page.
- **Honest about CAC-restricted scales** — Where raw lookup tables exist solely behind CAC portals (Space Force myFitness §7.1 raw rep charts and Navy Stationary Bike PRIMS calorie thresholds), MilPTCalc discloses the policy rather than guessing unofficial scores.

## Screenshots

### All-5-Branch 2026 Readiness Hub

![MilPTCalc 2026 Military PT & WHtR Hub across all five U.S. military branches](screenshots/home.png)

### Air Force PT Test Calculator (2026 PFRA)

![MilPTCalc Air Force 2026 PFRA calculator with 50/20/15/15 scoring and altitude groups](screenshots/air-force-pt-calculator.png)

### Army AFT & Standalone WHtR Calculator (2026)

![MilPTCalc Army AFT calculator with Combat 350 vs General 300 switch and DA Form 5500 WHtR](screenshots/army-aft-calculator.png)

### Navy PRT & BCA Calculator (CY2026)

![MilPTCalc Navy CY2026 PRT and Step-1/Step-2 BCA calculator](screenshots/navy-prt-calculator.png)

### Marine Corps PFT Calculator (2026)

![MilPTCalc Marine Corps PFT calculator with MARADMIN 613/25 Combat Arms toggle](screenshots/marine-pft-calculator.png)

### 5-Branch WHtR Comparator

![MilPTCalc 5-branch WHtR comparator showing 70 inch / 38.5 inch cross-service divergence](screenshots/military-whtr-calculator.png)

## Under the hood

MilPTCalc is a React 19 + TanStack Start web application deployed on Cloudflare Workers. The Worker serves SSR HTML, JSON-LD, `/sitemap.xml`, `/robots.txt`, and `/llms.txt`; every scoring engine and official lookup table executes 100% locally in the visitor's browser.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the decoupled 5-branch engine design, data verification pipeline, and testing architecture.

## Disclaimer & repository scope

MilPTCalc is an independent reference tool and is **not** affiliated with, endorsed by, or an official publication of the U.S. Department of Defense or any military service branch. Official record assessments are governed exclusively by current branch directives and systems of record (`myFitness`, `DTMS`, `PRIMS`, `MCTIMS`).

This repository is the public showcase and architecture note for **MilPTCalc**. Production application source is maintained separately. All screenshots are 1280×800 captures taken directly from the live calculators.

## Links

- Website: <https://milptcalc.com/>
- [Air Force PT Test Calculator (2026 PFRA)](https://milptcalc.com/air-force-pt-calculator)
- [Army AFT Calculator (2026 Standards)](https://milptcalc.com/army-aft-calculator)
- [Navy PRT & BCA Calculator (CY2026)](https://milptcalc.com/navy-prt-calculator)
- [Marine Corps PFT Calculator (2026)](https://milptcalc.com/marine-pft-calculator)
- [Marine Corps CFT Calculator (2026)](https://milptcalc.com/marine-cft-calculator)
- [Space Force HPA Calculator (2026)](https://milptcalc.com/space-force-hpa-calculator)
- [2026 Military WHtR Calculator (All 5 Branches)](https://milptcalc.com/military-whtr-calculator)
- [2026 Official Sources](https://milptcalc.com/about)
- [Technical note: Modeling 2026 U.S. military PT & WHtR divergence in the browser](https://xeon-space.com/posts/milptcalc-2026-military-pt-whtr-engines/)
