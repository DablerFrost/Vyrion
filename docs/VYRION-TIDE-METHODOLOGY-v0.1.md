# VYRION TIDE — Methodology v0.1

## Status and provenance — read this first

**Version:** v0.1 — DRAFT. Not locked. This document describes the TIDE ocean methodology as designed. No remediation deployment is claimed under it.

**Provenance:** Written December 7, 2026, from the live TIDE module page (`tide.html`). This document was **not** recovered from an earlier file. The TIDE page's ledger entry dated March 20, 2026 describes a prior-art methodology file that does not exist in this repository; this v0.1 is a new draft that restates the methodology as published on that page. It is not backdated, and it must not be cited as the March 2026 file.

**What changed on December 7, 2026:** the TIDE page's Proof section linked to this file and it did not exist (live 404). This draft closes that gap with only what the page itself already states. Nothing in this document is sourced from anywhere else.

**Weights — stated plainly:** the TIDE page's ledger entry claims "Weights defined." No weights for the seven ocean variables are published anywhere on the TIDE page, so **no weights are defined in this version.** A future version that defines weights must state them explicitly and be versioned accordingly. Nothing here is filled in by guesswork.

**Open Proof Protocol:** Find an error in any indicator, source, formula, or derivation — report it to contact@vyrion.earth. Corrections are published as permanent, timestamped entries in CHANGELOG.md. No original entries are ever deleted.

---

## 1. What TIDE is

VYRION TIDE (Module 06) is a scalable ocean remediation intelligence platform — AI-routed plastic capture hardware, atmospheric and filter-based water purification, and ocean acidification mitigation protocols. Where planetary data meets ocean-scale action.

**Phase:** Architecture Defined. TIDE's three core systems — plastic capture routing, water purification, and acidification mitigation — are in protocol design phase. Hardware specifications are being finalized. ATLAS ocean data integration is architecture-complete.

## 2. The Ocean system score

The Ocean system is one of the eight Index systems scored by VYRION (see VYRION-METHODOLOGY-V1.0.md). As displayed on the TIDE page, the ocean system score is **34.0**, against a pre-industrial baseline of 100. Surface pH is down 0.1 against baseline; plastic is up 8,000%.

TIDE scores the ocean on **7 tracked variables**, each measured against the pre-industrial 1850–1900 baseline = 100:

| Variable | Score as displayed | Page status |
|---|---|---|
| Surface Acidity | 19.0 | CRITICAL |
| Plastic Pollution | 12.0 | CRITICAL |
| Dead Zone Coverage | 38.0 | WARNING |
| Sea Surface Temp | 42.0 | WARNING |
| Coral Cover | 28.0 | CRITICAL |
| Marine Biodiversity | 49.0 | WARNING |
| Thermohaline Circulation | 55.0 | MONITOR |

Scores and statuses are as displayed on the TIDE module page. The methodology for how each variable's score is computed from its underlying data is not published on the page and is not defined in this version — that is a stated gap, not a hidden one.

## 3. The three systems

### System 01 — Plastic Capture (Gyre Intercept Array)

Modular floating capture arrays deployed via AI current-modeling. ATLAS feeds real-time surface current, wind, and plastic density data into the routing engine to maximize interception per unit deployed. Arrays are solar-powered, GPS-anchored, and transmit haul weight back to TIDE HQ in real time.

Published targets: 100 km² coverage per array, 5 priority gyre zones, 24-hour AI routing refresh.

**System 01B — AI Routing Engine (Current-Predictive Dispatch):** a neural network trained on 30 years of NOAA surface current data, satellite-tracked plastic trajectories (CLEO, OSPAR), and wind models. Outputs 14-day optimal array positioning recommendations. Integrates the ATLAS live feed for daily recalibration. Open weights are published on release.

### System 02 — Water Purification

- **System 02A — Atmospheric Water Generation:** condensation-based AWG units target arid and semi-arid regions with humidity ≥ 30%. TIDE AWG-M1 (modular, 500 L/day) and AWG-M10 (municipal, 10,000 L/day) form the hardware stack. Solar-powered. Salt-tolerant membranes allow coastal deployment.
- **System 02B — Membrane Filtration Network:** graphene-oxide enhanced reverse osmosis membranes targeting heavy metals, PFAS, biological pathogens, and microplastics. Filtration threshold < 0.1 μm; pathogen removal spec 99.99%. Designed for rapid deployment in post-disaster water access scenarios. The filter network publishes water quality data to the ATLAS open API in real time — every filtered litre is a data point.

### System 03 — Acidification Mitigation (OAE)

Electrochemical ocean alkalinity enhancement, documented in full in TIDE-OAE-PROTOCOL-v0.1.md.

## 4. ATLAS integration

TIDE draws pH, temperature, dissolved oxygen, salinity, and plastic density data from the ATLAS global sensor network, on a 15-minute refresh. All TIDE operational data flows back to ATLAS, making every TIDE deployment a permanent addition to the planetary intelligence record.

TIDE's routing and optimization models are built on open-weights architecture. Every routing decision is logged with the input data that produced it. No black-box scoring.

## 5. What v0.1 does not contain

- No weights for the seven ocean variables (see the weights note above).
- No per-variable computation methodology.
- No deployment results, field data, or remediation outcomes — none are claimed.
- The OAE protocol is documented separately in TIDE-OAE-PROTOCOL-v0.1.md.

---

*VYRION TIDE Methodology v0.1 — draft, December 7, 2026. Module 06. Part of the VYRION open-proof documentation set.*
