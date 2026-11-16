# HDM Chapter 5 — Summarization Spec (Storm Drain Systems)

**Source:** `docs/manuals/MDOTSHADrainageManual.pdf`
**Chapter:** 5 — Storm Drain Systems
**PDF pages:** 139–181 | **Manual pages:** 5-1 to 5-43
**Page offset:** PDF page = manual page + 138 (e.g., manual 5-10 = PDF 148)

---

## Purpose

This spec directs Sonnet agents to produce the wiki-style summaries that collectively
replace the single-file placeholder `hdm/ch05_storm_drain_systems.md` referenced in
`hdm/INDEX.md`. The chapter is split into multiple output files because it covers
~43 manual pages and must preserve every equation (5.1–5.19 + Eq. 5.20 Kb), every
numeric limit (REQUIRED/ALLOWABLE/PROHIBITED), and two large tables (5-1 and 5-4).

An auditor uses each part file as a checklist against the PDF: every bullet below
must appear (or be explicitly addressed) in the corresponding output file, with the
page citation preserved.

---

## Output Files (Proposed Names)

The set below replaces one line in `hdm/INDEX.md`:

| Output file | Covers | Spec part |
|-------------|--------|-----------|
| `hdm/ch05a_overview_design_spread.md`     | §5.1 Overview & definitions, §5.2 General Considerations (inlets, conduit, median, access, utilities), §5.3.1 Design Frequency, §5.3.2 Design Spread + Table 5-1 | [ch05_part1.md](ch05_part1.md) |
| `hdm/ch05b_inlet_design.md`               | §5.3.3 Inlets: types, locations, spacing process, on-grade/sump equations (Eqs 5.1–5.14), Tables 5-2 & 5-3, Figures 5-1 to 5-4 | [ch05_part2.md](ch05_part2.md) |
| `hdm/ch05c_pipes_access_bends.md`         | §5.3.4 Pipes (sizes, slope, velocity), §5.3.5 Outfall Stability, §5.3.6 Access Holes (spacing), §5.3.7 Bend Structures (Eqs 5.15–5.16) | [ch05_part3.md](ch05_part3.md) |
| `hdm/ch05d_hgl_analysis_roadway.md`       | §5.4 Hydraulic Gradient Calculations (Eqs 5.17–5.20 + HEC-22 manhole method), junction controlling angle, §5.5 Roadway geometrics | [ch05_part4.md](ch05_part4.md) |
| `hdm/ch05e_design_aids_kb_table.md`       | §5.6 References, §5.7 Design Aids: Table 5-4 Kb values verbatim, Figures 5-9 to 5-17 descriptions, inlet-spacing & storm-sewer forms | [ch05_part5.md](ch05_part5.md) |

After the summaries are written, update `hdm/INDEX.md`: replace the single row
`| 5 | Storm Drain Systems | ... | ch05_storm_drain_systems.md |` with five rows
pointing at the files above (same chapter number, split by sub-topic).

---

## Parts List (Spec Files)

| Part | PDF pages | Manual pages | Primary topics | Feeds output |
|------|-----------|--------------|----------------|--------------|
| [ch05_part1.md](ch05_part1.md) | 139–148 | 5-1 to 5-10 | Overview, definitions, general considerations, design frequency, design spread, Table 5-1 | ch05a |
| [ch05_part2.md](ch05_part2.md) | 149–158 | 5-11 to 5-20 | Inlet types, locations, spacing, grate on-grade/sump, curb-opening on-grade/sump, Eqs 5.1–5.14, Tables 5-2/5-3 | ch05b |
| [ch05_part3.md](ch05_part3.md) | 159–162 | 5-21 to 5-24 (part) | Pipes §5.3.4, Outfall §5.3.5, Access Holes §5.3.6, Bend Structures §5.3.7 (Eqs 5.15, 5.16); start of §5.4 HGL (Eqs 5.17, 5.18) | ch05c + ch05d intro |
| [ch05_part4.md](ch05_part4.md) | 163–168 | 5-25 to 5-30 | §5.4 HGL continued (Eq 5.19 structure loss, Eq 5.20 Kb HEC-22 manhole method, junction controlling angle, limitations), §5.5 Roadway geometrics | ch05d |
| [ch05_part5.md](ch05_part5.md) | 169–181 | 5-31 to 5-43 | §5.6 References, §5.7 Design Aids: Table 5-4 Kb values (verbatim), Figures 5-9 to 5-17 (head loss charts, benching, channelization, forms) | ch05e |

---

## Standard Template for Every Output File

Each `ch05*_*.md` output file must follow this skeleton (per CLAUDE.md
"Summarization Workflow"):

```markdown
# HDM Ch.5 — [Sub-topic title]
**Source:** `docs/manuals/MDOTSHADrainageManual.pdf`
**Pages:** [manual page range] (PDF pages [PDF range])

## Overview
One paragraph — what this slice covers and why it matters for design/review.

## [Topical Section 1]
Actionable content. Numerical thresholds in short bullets with page cite.
Equations in code blocks. Define every variable including units.

## [Topical Section 2]
...

## Allowable / Required / Prohibited Summary
Short bullet list distinguishing shall (REQUIRED), may (ALLOWABLE),
should (RECOMMENDED), shall not / avoid (PROHIBITED).

## Cross-Manual Notes
SWM Ch.8, HEC-22 Ch.4–7, HDM Ch.2/3/4 cross-refs.

## Key Points / Notes (optional)
Non-obvious items, exceptions, FHWA research caveats.
```

---

## Citation Format

- Intra-chapter: `[HDM §5.X.X, p.5-XX]`
- Example: curb-opening weir equation → `[HDM §5.3.3.H, p.5-19]`
- Table ref: `[HDM Table 5-1, p.5-10]`
- Equation ref: `[HDM Eq. 5.7, p.5-16]`
- Figure ref: `[HDM Fig. 5-5, p.5-21]`

## Conventions for REQUIRED / ALLOWABLE / PROHIBITED

Classify each numeric limit by the verb used in the manual:

| Verb in manual | Classification |
|----------------|----------------|
| shall, must, is required | **REQUIRED** |
| may, can | **ALLOWABLE** |
| should, preferred, desirable, recommended | **RECOMMENDED** |
| shall not, is not allowed, is prohibited, avoid | **PROHIBITED** |
| "with approval of HHD / design exception" | **ALLOWABLE (with approval)** |

Flag each as the primary header on the bullet, e.g.:
- **REQUIRED** — Minimum longitudinal pipe diameter: 15 in between first two
  structures, 18 in thereafter [HDM §5.3.4.A, p.5-21].

---

## Auditor Checklist (High-Level)

Across the five output files, confirm the auditor can find every one of:

- [ ] All 20 equations (Eqs 5.1 through 5.20) with variable definitions + units
- [ ] Table 5-1 Criteria for Inlet Design (verbatim)
- [ ] Table 5-2 Splash-Over Velocity Equations (verbatim or exact form per grate)
- [ ] Table 5-3 Opening Ratios for Various Grate Types (verbatim)
- [ ] Table 5-4 Kb Values (verbatim, 0° to 90°, three columns)
- [ ] Figures 5-1 through 5-17 (described; chart figures include use-of-figure notes)
- [ ] Every "shall / must / shall not" statement classified
- [ ] Every numeric threshold (spread, velocity, slope, cover, spacing, depth) with page cite
- [ ] Cross-references to HDM Ch.2 (hydrology), Ch.3 (channels), Ch.4 (culverts/pipe
      materials/cover §4.9.4), HEC-22 2009 (3rd ed., manhole loss method),
      SWM Ch.8 (PGCo storm drain) flagged where appropriate
