# HEC-22 Ch.8 & Ch.9 Summarization Spec

**Source PDF:** `docs/manuals/hif24006.pdf` (FHWA HEC-22, 4th Ed., Feb 2024, 311 pages)
**Page offset:** PDF page = manual page + 32 (verified: Ch.1 starts at manual p.1 / PDF p.36; Ch.2 starts at manual p.5 / PDF p.37)

---

## Output File Plan (per INDEX.md)

| Output File | HEC22 Pages | PDF Pages | Spec Part(s) |
|-------------|------------|-----------|--------------|
| `ch08_storm_drain_structures.md` | 127–135 | 159–168 | [ch08_part1.md](ch08_part1.md) |
| `ch09a_hydraulics.md` | 137–156 | 169–188 | [ch09a_part1.md](ch09a_part1.md), [ch09a_part2.md](ch09a_part2.md) |
| `ch09b_design.md` | 157–177 | 189–209 | [ch09b_part1.md](ch09b_part1.md), [ch09b_part2.md](ch09b_part2.md) |

Each spec part covers ≤12 PDF pages. Executing agents produce the three output files by concatenating the content required by each part under one output filename. The HGL/EGL worked example (manual p.165–177) is lengthy; part ch09b_part2 covers it as a worked procedure validation, not a verbatim transcription.

---

## Summary File Template (Executing Agents Follow This)

```
# HEC-22 Ch.X — [Chapter Title]
**Source:** `docs/manuals/hif24006.pdf`
**Pages:** X–XX (HEC22 manual pages)

## Overview
One paragraph — what the chapter covers and why it matters for PGCo storm drain design.

## [Topical Sections]
Actionable content: requirements, thresholds, equations, criteria.

### Equations
Code-block each equation with its number [HEC22 Eq. 9.X]. Define every variable with units (U.S. + SI constants). Cite page.

### Tables
Reproduce verbatim where numeric (Manning's n, Kah, CB, Ke values). Cite page.

### Design Criteria
Short bullets labelled **REQUIRED** (shall), **ALLOWABLE** (may), **RECOMMENDED** (should/typically). Every numeric limit with page cite.

## Cross-Manual Notes
- PGCo SWM §8.3.3–8.3.4 — pipe/structure design parallels
- MDOT HDM Ch.5 — storm drain cross-references

## Key Points / Notes
Non-obvious items, exceptions, sources (AASHTO, UDFCD, ASCE, FHWA refs).
```

**Citation format:** `[HEC22 §X.X, p.XXX]` using manual page numbers.

---

## Spec Part Index

| Part | Covers | HEC22 Pages | PDF Pages |
|------|--------|------------|-----------|
| ch08_part1 | Ch.8 all — Inlet structures, Access Holes, Junction Chambers, Transitions, Flow Splitters, Siphons, Flap Gates | 127–135 | 159–168 |
| ch09a_part1 | §9.1.1–9.1.6.5 — Flow assumptions, Manning's for pipe, HGL/EGL concept, Outfalls, Friction/Exit/Bend/Transition/Junction losses | 137–146 | 169–178 |
| ch09a_part2 | §9.1.6.6–9.1.6.7 — Approximate (Kah) + FHWA access hole energy loss method (benching, angled, plunging), all equations 9.10–9.31 | 147–156 | 179–188 |
| ch09b_part1 | §9.2 Design Considerations (frequency, Tc, min velocity/grade, cover, alignment, maintenance) + §9.3 Preliminary Design procedure | 157–162 | 189–194 |
| ch09b_part2 | §9.4 HGL/EGL evaluation procedure (steps 4–9, Tables 9.6 & 9.7) + Example 9.2 worked procedure capture | 163–177 | 195–209 |

Total: 5 spec parts covering 50 PDF pages (159–209).
