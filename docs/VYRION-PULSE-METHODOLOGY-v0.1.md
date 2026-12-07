# VYRION PULSE — Methodology v0.1

## Status and provenance — read this first

**Version:** v0.1 — DRAFT. Not locked. This document describes the PULSE architecture as designed. No credits have been issued under it, and no deployment is claimed.

**Provenance:** Written December 7, 2026, from the live PULSE module page (`pulse.html`). This document was **not** recovered from an earlier file. The PULSE page's ledger entry dated March 20, 2026 describes a prior-art methodology file that does not exist in this repository; this v0.1 is a new draft that restates the architecture as published on that page. It is not backdated, and it must not be cited as the March 2026 file.

**What changed on December 7, 2026:** the PULSE page's Proof section linked to this file and it did not exist (live 404). This draft closes that gap with only what the page itself already states. Nothing in this document is sourced from anywhere else.

**Open Proof Protocol:** Find an error in any indicator, source, formula, or derivation — report it to contact@vyrion.earth. Corrections are published as permanent, timestamped entries in CHANGELOG.md. No original entries are ever deleted.

**Investment Notice:** PULSE is an informational architecture document. It is not investment advice and does not constitute a recommendation to buy, sell, or hold any security. See INVESTABLE-DISCLAIMER.md.

---

## 1. What PULSE is

VYRION PULSE (Module 08) is a tokenized marketplace for verified carbon, biodiversity, water, and soil credits. Corporations meet compliance obligations at verified quality. Governments monetize land and sea restoration. PULSE is the economic engine of the VYRION ecosystem — the architecture that turns planetary accountability into incentive.

**Phase:** Architecture Defined. The four credit streams are in tokenization design phase. The ATLAS verification backbone is architecture-complete. CONSCIENCE integration is live as the demand-side accountability layer.

**Why it exists:** the voluntary carbon market has a quality crisis. As cited on the PULSE page, 90%+ of carbon credits fail verification (Science, 2023). PULSE is architected so that verification comes first and the credit second.

## 2. The four credit streams

| Stream | Unit | What is credited | Verification source | Status |
|---|---|---|---|---|
| PULSE-C — Carbon | tCO₂e | Verified sequestration / removal and avoidance | ATLAS TROPOMI satellite methane and CO₂ data + CANOPY forest biomass monitoring, against a dynamic satellite baseline | Architecture Defined |
| PULSE-B — Biodiversity | NCU, denominated in SBU (standardised biodiversity units) | Species recovery, habitat restoration, species monitoring | GBIF species abundance verification + ATLAS habitat patch mapping + CANOPY reforestation species composition data | Architecture Defined |
| PULSE-W — Water | WSU (water stewardship unit) | Watershed restoration, aquifer recharge, agricultural water efficiency | TIDE + ATLAS live measurement backbone (soil moisture satellite data, streamflow sensors, atmospheric water model outputs), against basin-specific baselines | Research Phase |
| PULSE-S — Soil | SCU (soil carbon unit) | Soil carbon sequestration + soil health | ROOT module soil sensor networks + satellite-derived soil organic carbon proxies (Sentinel-2 derived NDVI correlation) + in-situ sampling protocols | Research Phase |

## 3. The satellite verification standard

The satellite is the auditor. PULSE-C issues carbon credits only when ATLAS satellite data, combined with CANOPY forest biomass monitoring, confirms verified sequestration against a dynamic satellite baseline. No methodology consulting firm is required. No auditor conflict of interest.

Every credit carries its geospatial proof hash — traceable to the square metre, to the date.

Target measurement uncertainty for PULSE-C is ±2%. PULSE-C is aligned to CORSIA as its compliance standard. PULSE-B is aligned to the TNFD reporting framework. PULSE-W is aligned to the Alliance for Water Stewardship (AWS).

## 4. Permanence and reversal

Credits are not permanent by declaration. They stay valid only while the verified state holds:

- **PULSE-B (NCUs):** denominated in SBUs, accounting for species richness, endemic value, and recovery trajectory. An NCU expires if ATLAS detects habitat reversal. Every living NCU is a live satellite signal.
- **PULSE-S (soil):** permanence risk is accounted for explicitly. Sequestration is credited over a 10-year rolling window, with automatic decay if ROOT detects degradation.

## 5. CONSCIENCE integration

CONSCIENCE is PULSE's demand-side accountability layer. The Corporate Pledge Integrity Score drives credit uptake: verified corporate pledges create the demand that verified credits supply. Retired credits generate CONSCIENCE score adjustment signals in real time (see PULSE-EXCHANGE-v0.1.md).

## 6. What v0.1 does not contain

- No credit issuance, retirement, or transaction has occurred under this methodology.
- No tokenization specification is finalized; tokenization is in design phase.
- No weights, prices, or market volumes are stated — none are published on the PULSE page, and none are invented here.
- Exchange matching rules, settlement mechanics, and the sovereign issuance layer are documented separately in PULSE-EXCHANGE-v0.1.md.

---

*VYRION PULSE Methodology v0.1 — draft, December 7, 2026. Module 08. Part of the VYRION open-proof documentation set.*
