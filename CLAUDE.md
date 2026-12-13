# PG County SWM & Drainage Knowledge Base

## Project Purpose
Summarize and cross-reference stormwater management and highway drainage design manuals for
Prince George's County, Maryland. Functions as a quick-reference knowledge brain for design,
permitting, and regulatory compliance tasks.

---

## Manuals

| ID | Title | File | Agency | Date |
|----|-------|------|--------|------|
| **SWM** | PG County Stormwater Management Design Manual | `docs/manuals/Stormwater Management Design Manual (PDF).pdf` | PGCo DPIE | Sept 2014 |
| **HDM** | Maryland Highway Drainage Manual | `docs/manuals/MDOTSHADrainageManual.pdf` | MDOT SHA | Sept 2023 (Rev. Mar 2026) |
| **HEC22** | Urban Drainage Design, 4th Ed. | `docs/manuals/hif24006.pdf` | FHWA | Feb 2024 (FHWA-HIF-24-006) |

---

## Citation Format

- `[SWM §X.X, p.X-X]` — PGCo SWM Design Manual (Sept 2014)
- `[HDM §X.X, p.X-X]` — MDOT SHA Highway Drainage Manual (Sept 2023)
- `[HEC22 §X.X, p.XX]` — FHWA HEC-22, 4th Edition (Feb 2024)

Example: Rational Method in SWM → `[SWM §8.2.1, p.8-2]`

---

## Core Formulas Quick Reference

### Rational Method — Peak Runoff
```
Q = CiA
```
- Q = peak runoff (cfs) | C = runoff coefficient | i = rainfall intensity (in/hr) | A = area (ac)
- Apply to drainage areas < 200 ac
- Refs: [SWM §8.2.1] · [HDM §2.7] · [HEC22 Ch.3]

### Manning's Equation — Open Channel / Pipe Flow
```
Q = (1.486/n) · A · R^(2/3) · S^(1/2)    [U.S. customary]
Q = (1.0/n)   · A · R^(2/3) · S^(1/2)    [SI]
```
- n = roughness coefficient | A = flow area (ft²) | R = hydraulic radius (ft) | S = slope (ft/ft)
- Refs: [SWM §8.3–8.4] · [HDM §3.7] · [HEC22 Ch.7]

### NRCS Curve Number — Runoff Depth
```
Q = (P - 0.2S)² / (P + 0.8S)    where  S = (1000/CN) - 10
```
- Q = runoff depth (in) | P = rainfall depth (in) | CN = NRCS curve number | S = max retention (in)
- Refs: [SWM §8.2.4] · [HDM §2.8]

### Time of Concentration — Kirpich Formula
```
Tc = 0.0078 · L^0.77 · S^(-0.385)
```
- Tc (min) | L = hydraulic length (ft) | S = average watershed slope (ft/ft)
- Refs: [HDM §2.5] · [SWM §8.2.2]

### ESD Water Quality Volume (Maryland)
```
WQv = P × Rv × A / 12
  Rv = 0.05 + 0.009(I)
```
- WQv (ac-ft) | P = 1-in design storm | Rv = volumetric runoff coeff. | I = % impervious | A = area (ac)
- Refs: [SWM §5.2.4; §9.6.2]

---

## Reference Files

| File | Coverage |
|------|---------|
| [`docs/knowledge/pgco_swm_ref.md`](docs/knowledge/pgco_swm_ref.md) | PGCo SWM — chapters, BMP sizing, permit process, floodplain |
| [`docs/knowledge/mdot_drainage_ref.md`](docs/knowledge/mdot_drainage_ref.md) | MDOT HDM — hydrology, channels, culverts, climate change |
| [`docs/knowledge/hec22_ref.md`](docs/knowledge/hec22_ref.md) | HEC-22 — gutters, inlets, storm drain pipes, detention, pumps |
| [`docs/knowledge/drainage_details/`](docs/knowledge/drainage_details/README.md) | Standard drainage details (MDOT SHA, MCDOT, PG County SD-series): depth/cover limits, dimension tables, notes, citations; PG DPIE 2025 checklist; MCDOT criteria |

---

## Commits

- Plain language. Describe what changed and why.
- Do not reference AI tools, language models, or automated generation in commit messages or co-author lines.
- Focus on substance: what document was added, what section was summarized, what error was corrected.

---

## Summarization Workflow

**Reference example:** `C:\_AAA\WS_HH\ddot_doee_swm_guidelines_2026_v1\summary\` — same wiki-style format.

**File naming:** match source document, underscores for spaces, kebab for sections.
Example: `docs/knowledge/pgco_swm_ch08_storm_drain.md`

**Structure every summary with:**
```
# [Manual ID] Ch.X — [Chapter Title]
**Source:** `docs/manuals/<filename>.pdf`
**Pages:** X–XX (PDF page numbers)

## Overview
One paragraph — what the chapter covers and why it matters.

## [Topical Sections]
Actionable content: requirements, thresholds, equations, criteria.
Tables for numerical values. Code blocks for equations. Define every variable.

## Key Points / Notes (optional)
Non-obvious items, exceptions, cross-references to other manuals.
```

**Always capture — no exceptions:**
- Every equation with all variables defined and units stated (code block)
- Every numerical limit: pipe sizes, minimum slopes, minimum velocities, cover depths
- Every performance standard: allowable spread, interception efficiency (%), freeboard, HGL limits
- Tables verbatim: Manning's n, CN values, design frequencies, riprap classification, runoff coefficients
- Approval/permit triggers and stated exemptions (e.g., "DPIE approval required if below X")
- Cross-manual references (e.g., "see MSHA HDM for …")
- Material-specific rules (public vs. private, RCP vs. HDPE, urban vs. rural)

**Omit:** prose that just re-narrates a formula with no new information; procedural steps
already covered by a referenced appendix form; redundant worked examples.

When reading chapters:
1. Use `Read` tool with `pages` parameter — large PDFs require explicit page ranges
2. Cite every value as `[SWM §X.X, p.X-X]` — never state a threshold without a source
3. Flag: Chesapeake Bay Critical Area · MDE Three-Phase Review · NPDES · FEMA floodplain

---

## Regulatory Triggers

| Trigger | Authority | Manual Ref |
|---------|-----------|-----------|
| Chesapeake Bay Critical Area | PGCo / MDE | [SWM §1.6, §5.1.7] |
| NPDES Phase I MS4 Permit | EPA / MDE | [SWM §1.9] |
| 100-Year Floodplain | FEMA / PGCo | [SWM Ch.4] |
| MDE Three-Phase Comprehensive Review | MDE | [SWM §5.1.2] |
| TMDL / Phase II Watershed Implementation Plan | EPA / MDE | [SWM §1.10–1.11] |
| Waters of the U.S. (§404 Permit) | USACE | [HDM §4.3.2] |
| Environmental Site Design (ESD) | MDE | [SWM §5.2.1–5.2.2] |
| FEMA NFIP / Floodway Encroachment | FEMA | [HDM §4.3.3] · [HEC22 §2.3.8] |

---

## Key Abbreviations

BMP — Best Management Practice · CN — Curve Number · CPv — Channel Protection Volume
DPIE — PGCo Dept. of Permitting, Inspections & Enforcement · ESD — Environmental Site Design
HEC — Hydraulic Engineering Circular · MDE — Maryland Dept. of the Environment
MDOT SHA — MD Dept. of Transportation, State Highway Administration
NPDES — National Pollutant Discharge Elimination System · NRCS — Natural Resources Conservation Service
PGSCD — Prince George's Soil Conservation District · SDCP — Site Development Concept Plan
SDP — Site Development Plan · SDRG — Site Development Rough Grading · SWM — Stormwater Management
Tc — Time of Concentration · TMDL — Total Maximum Daily Load · WQv — Water Quality Volume
