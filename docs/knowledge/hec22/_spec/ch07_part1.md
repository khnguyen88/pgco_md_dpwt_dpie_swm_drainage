# Spec — Ch.7 Part 1: Inlet Types, Hydraulic Efficiency, Clogging, Safety

**PDF pp.** 113–122 · **Manual pp.** 81–90
**Sections covered:** Ch.7 intro, §7.1 (all subs: §7.1.1 Types/Uses, §7.1.2 Hydraulic Efficiency, §7.1.3 Clogging Potential, §7.1.4 Pedestrian/Bicycle/ADA)
**Target output:** `ch07a_inlet_types.md`

## Section List

- Ch.7 intro (p.81) — scope note: this manual does **not** cover bridge-deck drainage inlets (refer to HEC-21).
- §7.1 Inlet Types, Uses, and Selection (p.81)
  - §7.1.1 Inlet Types and Uses (p.81) — four inlet types + barrier-wall openings
  - §7.1.2 Hydraulic Efficiency (p.83) — grate testing by USBR; eight tested grates
  - §7.1.3 Clogging Potential (p.89)
  - §7.1.4 Pedestrian, Bicycle, and ADA Safety (p.90)

## Inlet Types (must appear verbatim)

1. **Grate inlets** — opening covered by a grate. Good over a wide gutter-grade range; lose less capacity as grade steepens than curb openings; prone to debris clogging.
2. **Curb-opening inlets** — vertical openings in the curb covered by a top slab. Most effective on flat slopes, in sags, and with floating debris. Effective where grade < 3%.
3. **Combination inlets** — curb opening + grate side-by-side. "Sweeper" configuration = curb opening extended upstream of the grate (acts as trash interceptor).
4. **Slotted inlets** — longitudinally cut pipe with transverse bars. Good for sheet flow interception (across roadway). On longitudinal slope, same hydraulic capacity as curb opening when debris not a factor; clogging-susceptible.
5. **Barrier-wall drainage openings** (temporary construction) — prefabricated rectangular openings analogous to curb-and-gutter but not designer-selectable. Reference Kranc et al. (2005) for sizing.

## Tables (reproduce verbatim)

- **Table 7.1 — Inlet grate types and specifications** (p.83). 8 rows: P-1-7/8 (parallel bar, 1-7/8" long bar, 48 mm); P-1-7/8-4 (parallel bar + 4" transverse rods); P-1-1/8 (parallel bar, 1-1/8"/29 mm); Curved Vane (3-1/4"/83 mm long, 4-1/4"/108 mm tx); 45°-60 Tilt-Bar (2-1/4"/57 mm); 45°-85 Tilt-Bar (3-1/4"/83 mm); 30°-85 Tilt-Bar (3-1/4"/83 mm); Reticuline (honeycomb, N/A). Footnote: "Spacing is on center."
- **Table 7.2 — Average debris handling efficiencies of grates** (p.90). Rank, Grate, Longitudinal Slope 0.005 (%), Longitudinal Slope 0.04 (%). Ranks 1–8:
  1. Curved Vane (46 / 61)
  2. 30°-85 Tilt-Bar (44 / 55)
  3. 45°-85 Tilt-Bar (43 / 48)
  4. P-1-7/8 (32 / 32)
  5. P-1-7/8-4 (18 / 28)
  6. 45°-60 Tilt-Bar (16 / 23)
  7. Reticuline (12 / 16)
  8. P-1-1/8 (9 / 20)
- **Table 7.3 — Inlet ranking for bicycle and pedestrian safety** (p.90). Ranks 1–7: P-1-7/8-4 · Reticuline · P-1-1/8 · 45°-85 Tilt-Bar · 45°-60 Tilt-Bar · Curved Vane · 30°-85 Tilt-Bar.

## Figures (reference list only, do not reproduce)

- Figure 7.1 Four storm drain inlet types (p.82). Figures 7.2–7.7 detailed grate drawings (pp.84–89).

## Numeric Limits / Requirements / Recommendations

- Curb openings effective on grade **< 3%** `[HEC22 §7.1.1, p.82]`.
- Typical grate dimensions (Table 7.1 range): L = 24–48 in, W = 15–36 in `[HEC22 §7.1.2, pp.84–88]`.
- P-1-7/8 parallel bar is **best hydraulic performer** but **not bicycle-safe** `[HEC22 §7.1.2, p.84]` — flag as design trade-off.
- Curved vane and tilt-bar grates **only work in the correct installation orientation** (vanes/bars angled toward oncoming gutter flow); backward installation renders them ineffective `[HEC22 §7.1.2 blue box, p.84]`.
- **RECOMMENDED** Mitigation against backward installation: offset anchor-bolt holes `[HEC22 p.84]`.
- All inlets **experience clogging**; sag-point inlets most vulnerable `[HEC22 §7.1.3, p.89]`.
- Reticuline grates were not tested below 4-in lateral bar spacing in lab studies; **Table 7.2 debris percentages are not an indication of field performance** `[HEC22 §7.1.3, p.89]`.
- Curb-opening inlets are **less prone to clogging** than grate inlets `[HEC22 §7.1.3, p.89]`.
- **RECOMMENDED** Use local experience and partial-clogging factors tailored by agency; some local DOTs apply clogging factors to `Table 7.2` values `[HEC22 §7.1.3, p.89]`.
- ADA-compliant grates have smaller openings and reduce interception efficiency `[HEC22 §7.1.4, p.90]`.
- All grates in Table 7.3 are bike/pedestrian safe **except P-1-7/8** (most bicycles) and **P-1-1/8** (very narrow racing tires) `[HEC22 §7.1.4, p.90]`.
- **Lessons from Experience: Inlets in the Roadway** (blue box p.81): grate inlets extending into pavement complicate subgrade/base compaction and future maintenance. Note as a RECOMMENDED consideration during layout.

## Tricky Points

- Table 7.1 grate IDs (P-1-7/8, P-1-7/8-4, P-1-1/8) are legacy FHWA/USBR nomenclature — the suffix number is the **longitudinal bar spacing**, "-4" indicates added 4-inch transverse rods for bike safety. Call this out.
- Table 7.2 includes "simulated leaves" lab-test efficiencies — do NOT misinterpret as field-performance percentages; cite the stated limitation.
- Curb-opening heights are typically 4–6 in (stated later in §7.2.2 p.96) — note here for selection context.
- Barrier-wall openings are a separate analytical case — flag that this manual adapts curb-inlet tools but does not provide direct barrier-wall design formulas.

## Cross-Manual Notes

- SWM §8 — PGCo storm drain chapter uses curb openings and combination inlets most commonly in urban/suburban retrofit; ADA considerations are driving grate-selection changes.
- MDOT HDM Ch.5 — State highway standard details reference these FHWA grate types; MDOT typical sections specify "P-1-7/8-4" equivalents for bike-route roadways.
- Bridge-deck drainage **is explicitly excluded** from HEC-22 Ch.7 — defer to **HEC-21 (FHWA 1993)** when on bridges, including the parapet drainage inlets in PGCo SWM.
