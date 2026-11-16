# HEC-22 Ch.5 & Ch.7 — Summarization Spec (README)

**Source PDF:** `docs/manuals/hif24006.pdf` (FHWA-HIF-24-006, Feb 2024, 311 pages)
**Scope:** Ch.5 Roadway Pavement Drainage (manual pp.37–57) and Ch.7 Inlet Design (manual pp.81–125)
**PDF-to-manual offset:** PDF page = manual page + 32 (Ch.2 starts manual p.5 at PDF p.37; Ch.1 starts manual p.1 at PDF p.33)
**Citation style (CLAUDE.md):** `[HEC22 §X.X, p.XX]` — always the **manual** page number, not the PDF page.

---

## Deliverable Output Files

Spec parts drive these final knowledge files in `docs/knowledge/hec22/`:

| Output file | Chapter | Sections | Manual pp. |
|-------------|---------|----------|-----------|
| `ch05_pavement_drainage.md` | 5 | §5.1–§5.3 | 37–57 |
| `ch07a_inlet_types.md` | 7 | §7.1 | 81–90 |
| `ch07b_inlets_on_grade.md` | 7 | §7.2 | 91–104 |
| `ch07c_inlets_in_sags.md` | 7 | §7.3 | 105–114 |
| `ch07d_inlet_location_median.md` | 7 | §7.4–§7.5 | 115–125 |

Note on Ch.7 split: the INDEX currently names a single `ch07_inlet_design.md`. The user's priority (spread/gutter, inlet interception & efficiency, clogging, equations, tables) warrants a 4-way split by location-of-use (on-grade vs sag) and by function (types vs placement), consistent with the chapter's own section structure. Update `INDEX.md` after the summaries are written to reference the four Ch.7 files.

---

## Spec Parts and Page Ranges

| Spec file | PDF pp. | Manual pp. | Target output |
|-----------|---------|-----------|---------------|
| `ch05_part1.md` | 69–80 | 37–48 | `ch05_pavement_drainage.md` (first half) |
| `ch05_part2.md` | 81–89 | 49–57 | `ch05_pavement_drainage.md` (second half) |
| `ch07_part1.md` | 113–122 | 81–90 | `ch07a_inlet_types.md` |
| `ch07_part2.md` | 123–136 | 91–104 | `ch07b_inlets_on_grade.md` |
| `ch07_part3.md` | 137–146 | 105–114 | `ch07c_inlets_in_sags.md` |
| `ch07_part4.md` | 147–157 | 115–125 | `ch07d_inlet_location_median.md` |

Each spec part runs ≤ ~12 PDF pages, keeping within the Read-tool constraint and auditor-review size.

---

## File Template (every output summary)

```markdown
# HEC22 Ch.X[.sub] — [Topic Title]
**Source:** `docs/manuals/hif24006.pdf`
**Pages:** XX–XX (manual) · PDF pp. YY–YY
**Section range:** §X.X – §X.X

## Overview
One paragraph. What the section covers; who uses it; how it links to the neighboring sections.

## [Topical Section 1 — e.g., Spread Criteria]
- Short declarative bullets.
- Numerical thresholds with page cites: `[HEC22 §5.1.1, p.38]`.
- Labels: **REQUIRED** (shall), **ALLOWABLE** (may), **RECOMMENDED** (should / good practice).

### Equation (number)
```
Formula in plain text
```
- Variable = definition, units (ft, ft/ft, cfs, etc.)
- `Ku` constants: list both CU and SI values when given.

### Table X.Y — [title verbatim]
Reproduce verbatim with footnotes.

## Design Procedure
Numbered steps; one line each.

## Key Points / Notes
- Non-obvious items, exceptions, blue-box "Lessons from Experience".
- Cross-manual notes: SWM Ch.8 (storm drain), MDOT HDM Ch.5 (pavement drainage).

## Cross-References
- Internal HEC-22: §A.B
- SWM §x.y, MDOT HDM §x.y
```

---

## Author Checklist (apply to every output file)

1. **Every equation** in the spec's "Equations" checklist is present, numbered, with all variables defined, units, and `Ku` constants (CU + SI).
2. **Every table** in the spec's "Tables" checklist is reproduced verbatim (headings, footnotes).
3. **Every numerical limit** flagged REQUIRED / ALLOWABLE / RECOMMENDED in the spec is captured with its page cite.
4. All page citations use **manual** page numbers in `[HEC22 §X.X, p.XX]` form.
5. No prose that merely restates a formula without new content; cut narrative that does not introduce a value, condition, or cross-reference.
6. Include cross-manual cues (SWM, MDOT HDM) called out in the spec.
7. "Lessons from Experience" blue boxes are summarized as RECOMMENDED notes.

---

## Auditor Use

The auditor reads each spec part, opens the PDF to the stated PDF pages, and verifies the output file contains every equation / table / limit / cross-reference the spec lists. Anything missing is a defect.
