# Spec — Ch.7 Part 2: Interception Capacity of Inlets on Grade

**PDF pp.** 123–136 · **Manual pp.** 91–104
**Sections covered:** §7.2 Interception Capacity of Inlets on Grade — §7.2.0 intro, §7.2.1 Grate Inlets, §7.2.2 Curb-Opening Inlets, §7.2.3 Slotted Inlets, §7.2.4 Combination Inlets, §7.2.5 Comparison of Interception Capacity
**Target output:** `ch07b_inlets_on_grade.md`

## Section List

- §7.2 Intro — efficiency E, bypass Qb concepts (p.91)
- §7.2.1 Grate Inlets (pp.92–96) — frontal flow, side flow, splash-over velocity, Example 7.1
- §7.2.2 Curb-Opening Inlets (pp.96–99) — length for 100% interception, depressed inlets, equivalent cross slope, Examples 7.2 & 7.3
- §7.2.3 Slotted Inlets (pp.99–100) — share curb-opening equations
- §7.2.4 Combination Inlets (pp.100–103) — side-by-side vs sweeper, Example 7.4
- §7.2.5 Comparison of Interception Capacity on Grade (pp.103–104) — Figures 7.13 & 7.14

## Equations (checklist — all Ku values must appear with CU and SI)

**General efficiency / bypass:**
- **Eq. 7.1** `E = Qi / Q` — inlet efficiency (p.91). Qi = intercepted ft³/s; Q = total gutter ft³/s.
- **Eq. 7.2** `Qb = Q − Qi` — bypass (carryover) flow (p.91).

**Grate inlets on grade (§7.2.1):**
- **Eq. 7.3** `Eo = Qw/Q = 1 − (1 − W/T)^2.67` — frontal flow ratio, uniform cross slope (p.92).
- **Eq. 7.4** `Qs/Q = 1 − Eo` — side-flow ratio (p.92).
- **Eq. 7.5** `Rf = 1 − Ku · (V − Vo)` — frontal-flow interception efficiency (p.92). **Ku = 0.09 (CU), 0.295 (SI).** V = gutter velocity ft/s; Vo = splash-over velocity ft/s (from **Figure 7.8**). `Rf ≤ 1.0`; if V < Vo, Rf = 1.0.
- **Eq. 7.6** `Rs = 1 / [1 + (Ku · V^1.8) / (Sx · L^2.3)]` — side-flow interception efficiency (p.93). **Ku = 0.15 (CU), 0.0828 (SI).** L = grate length ft (m).
- **Eq. 7.7** `E = Rf · Eo + Rs · (1 − Eo)` — total grate efficiency (p.94).
- **Eq. 7.8** `E'o = Eo · (A'w / Aw)` — adjusted frontal flow area ratio for composite gutter when grate width < W (p.94). A'w = flow area in grate width; Aw = flow area in depressed gutter width.
- **Eq. 7.9** `Qi = E · Q = Q · [Rf · Eo + Rs · (1 − Eo)]` — grate interception capacity (p.94).

**Curb-opening inlets on grade (§7.2.2):**
- **Eq. 7.10** `LT = Ku · Q^0.42 · SL^0.3 · [1/(n·Sx)]^0.6` — length for 100% interception, uniform cross slope (p.96). **Ku = 0.6 (CU), 0.817 (SI).**
- **Eq. 7.11** `Se = Sx + S'w · Eo` — equivalent cross slope for depressed curb opening (p.96). S'w = Sw − Sx = a/W.
- **Eq. 7.12** `LT = Ku · Q^0.42 · SL^0.3 · [1/(n·Se)]^0.6` — same as 7.10 with Se (p.97).
- **Eq. 7.13** `E = 1 − (1 − L/LT)^1.8` — efficiency of curb opening shorter than LT (p.97). Applies to uniform **and** composite cross slopes; also applies to slotted inlets.

**Clogging-/depth-based special notes for curb openings:**
- Eq. 7.10 may underestimate length (Schalla 2016, Muhammad 2018) for L ≥ 10 ft — blue box flags FHWA 2022a alternative approach (p.96).

## Tables (verbatim)

- **Table 7.4 — Interception and efficiency results for example** (p.95). Columns: Grate Type and Size (width × length) · Frontal Flow Efficiency Rf · Side Flow Efficiency Rs · Interception Qi (ft³/s). Four rows: P-1-7/8 (2×2) 1.0/0.038/3.15; Reticuline (2×2) 0.88/0.038/2.80; P-1-7/8 (2×4) 1.0/0.163/3.60; Reticuline (2×4) 1.0/0.163/3.60.

## Figures (reference, do not reproduce)

- **Figure 7.8** Splash-over velocity vs grate length, by grate type (p.93). Used for Vo lookup in Eq. 7.5. Reference whenever Eq. 7.5 is applied.
- **Figure 7.9** Depressed curb-opening inlet definition sketch (p.97). Defines h, a, W, Sx, Sw.
- **Figure 7.10** Slotted drain inlet photo (p.100).
- **Figure 7.11** Combination curb-opening with 45° tilt-bar grate (p.101).
- **Figure 7.12** Sweeper combination inlet photo (p.101).
- **Figure 7.13** Comparison of inlet interception capacity on grade (p.104). 12 curves at Q=0.09 m³/s (~3.2 cfs), n=0.016, Sx=0.03. Reference for qualitative behavior.
- **Figure 7.14** Comparison of inlet interception capacity, flow-rate variable (p.105). Same n, SL=0.06, Sx=0.03.

## Numeric Limits / Requirements / Recommendations

- Efficiency generally **decreases** as flow rate increases; interception capacity increases `[HEC22 §7.2, p.91]`.
- Depth at curb is the major factor in interception capacity for **both** grate and curb-opening inlets `[HEC22 §7.2, p.91]`.
- Flush-with-curb top-slab supports can reduce curb-opening effectiveness by up to **50%**, with debris possibly reducing it to near zero `[HEC22 §7.2, p.91]`.
- **RECOMMENDED** Recess intermediate top-slab supports several inches from the curb line and round them `[HEC22 §7.2, p.91]`.
- Slotted inlets function as side-weirs like curb openings `[HEC22 §7.2, p.91]`; FHWA tested slot widths **≥ 1.75 in** and concluded Eq. 7.10 & Eq. 7.13 apply (p.99).
- Equal-length combination inlet (grate + curb side-by-side) has interception **essentially the same as the grate alone** `[HEC22 §7.2, p.91]`.
- Sweeper combination = curb opening upstream of grate; interception = (curb opening upstream of grate) + (grate alone, with reduced approach flow) `[HEC22 §7.2.4, p.100]`.
- Curb-opening heights typically **4 to 6 in** `[HEC22 §7.2.2, p.96]`.
- Slotted drain overland capture: 1-, 1.75-, 2.5-in slots can capture 100% of up to 0.025 ft³/s/ft at depths 0.38–0.56 in on slopes 0.005–0.09; small splash-over at 0.040 ft³/s/ft `[HEC22 §7.2.3, p.100]`.
- Depressed curb opening increases interception ~40% under example conditions `[HEC22 §7.2.2, p.99 solution box]`.

## Example Computations to Include (keep step boxes)

- **Example 7.1 — Grate interception on grade** (pp.94–96). Four grate configurations. Table 7.4 is the deliverable.
- **Example 7.2 — Curb inlet on grade, undepressed vs depressed** (pp.97–99): A) Qi = 1.08 cfs undepressed; B) Qi = 1.56 cfs depressed; ~40% increase.
- **Example 7.3 — Curb-opening length on grade** (p.99): required LT = 11.7 ft for 100% interception.
- **Example 7.4 — Sweeper combination inlet on grade** (pp.102–103): Qi = 1.76 cfs ≈ 100% of 1.77 cfs approach.

## Tricky Points

- **Splash-over velocity Vo** comes from Figure 7.8 and is **grate-specific** — the summary should explicitly cite Figure 7.8 whenever Eq. 7.5 is used.
- Eq. 7.11 uses `S'w` (= Sw − Sx = a/W), **not Sw** — a common error. a is often given in inches (1 in = 1/12 ft) — spell out the unit conversion.
- Eq. 7.6 Ku values differ from Eq. 7.5 Ku values — do not reuse.
- Eq. 7.3 and Eq. 5.5–5.7 (from Ch.5) share `Eo` but are **different expressions**: Eq. 7.3 is uniform cross slope; the composite form uses Eq. 5.7 (iterative). Example 7.2 step B1 refers back to Example 5.2(B).
- In a sweeper combination, the "grate inlet" interception uses the **reduced** approach flow (Q − Qic), where Qic is curb-opening-upstream interception — follow Example 7.4 steps 4–6 carefully.
- Blue-box FHWA 2022a alternative on curb openings ≥ 10 ft length: note as a caveat; the manual still uses Eq. 7.10 as primary.

## Cross-Manual Notes

- SWM Ch.8 — PGCo SWM minor-system design frequency is 10-yr; bypass flow Qb is routed to the next downstream inlet; use Eq. 7.2 and the inlet-spacing procedure.
- MDOT HDM Ch.5 adopts these same FHWA interception equations; MDOT standard details for P-1-7/8-4 and curb openings implicitly reference these constants.
- Rational Method inflow to each inlet uses HEC-22 Ch.4 = SWM §8.2.1 = MDOT HDM §2.7 (same formula).
