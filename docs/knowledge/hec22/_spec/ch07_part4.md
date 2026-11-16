# Spec — Ch.7 Part 4: Inlet Location, Flanking, Median & Embankment Inlets

**PDF pp.** 147–157 · **Manual pp.** 115–125
**Sections covered:** §7.4 Inlet Location (all subs), §7.5 Median and Embankment Inlets (both subs)
**Target output:** `ch07d_inlet_location_median.md`

## Section List

- §7.4 Inlet Location (p.115)
  - §7.4.1 Geometric Controls (p.115) — fixed-location list
  - §7.4.2 Inlet Spacing on Continuous Grades (pp.115–120) — 5-step procedure; Example 7.9
  - §7.4.3 Flanking Inlets (pp.120–121) — Eqs. 7.22, 7.23; Example 7.10
  - §7.4.4 Spread in a Sag Curve (p.122)
- §7.5 Median and Embankment Inlets (p.122)
  - §7.5.1 Median and Roadside Ditch Inlets (pp.122–125) — Eqs. 7.24, 7.25; Example 7.11
  - §7.5.2 Embankment Inlets (p.125) — HEC-14 reference

## Equations (checklist)

**Flanking inlets (§7.4.3):**
- **Eq. 7.22** `X = (74 · d · K)^0.5` — maximum distance from bottom of sag to flanking inlet, in feet (p.121). d = depth of water over inlet in bottom of sag, ft (m); K = vertical curve constant ft/percent (m/percent). Note: the Ku here is the embedded 74 constant — stays 74 in CU. (SI form derived in source.)
- **Eq. 7.23** `K = L / (G2 − G1)` — vertical curve constant (p.121; same form as Eq. 5.1). L = horizontal length of VC ft (m); G1, G2 = approach grades (percent).

**Median / ditch inlets (§7.5.1):**
- **Eq. 7.24** `Q = (Ku / n) · A · R^0.67 · SL^0.5` — Manning's for open channel (p.123). **Ku = 1.49 (CU), 1.0 (SI).** A = flow area ft² (m²); R = hydraulic radius ft (m); SL = bed slope ft/ft.
- **Eq. 7.25** `Eo = W / (B + d · z)` — frontal flow ratio for trapezoidal channel (p.123). W = inlet width ft (m); B = bottom width of trapezoid ft (m); d = flow depth ft (m); z = side slope (1:z).

Example 7.11 also applies, verbatim:
- Eq. 7.5 (Rf), Eq. 7.6 (Rs) from Part 2, plus **total efficiency** E = Eo·Rf + Rs·(1−Eo) for the median-ditch grate.
- Eq. 7.14 (weir flow Qi = Cw · √(2g) · P · d^1.5) used to size downstream berm height for 100% interception.

## Fixed-Location List — §7.4.1 Geometric Controls (reproduce as bullets)

Inlets go at these locations **before** hydraulic spacing calculations:
- All low points in gutter grade.
- Immediately up-gradient of median breaks, entrance/exit ramp gores, crosswalks, and street intersections (any point water could flow onto roadway).
- Immediately up-gradient of bridges (prevent pavement drainage onto deck).
- Immediately down-gradient of bridges (intercept deck drainage).
- Immediately up-gradient of cross-slope reversals.
- Immediately up-gradient from pedestrian crosswalks.
- At the end of channels in cut sections.
- On side streets immediately up-gradient from intersections.
- Behind curbs, shoulders, or sidewalks to drain low areas.

## Inlet Spacing 5-Step Procedure (reproduce verbatim as numbered steps)

1. **Plan the design sequencing** — confirm design frequency / allowable spread / max inlet spacing; mark geometric-control inlets; start at high point; set initial trial drainage area (~300–500 ft long).
2. **Calculate gutter discharge** — drainage area, C, Tc, intensity, Rational Method Q.
3. **Estimate spread** — SL at inlet (including superelevation), Sx, W; total gutter flow (including upstream bypass); use Ch.5 methods for T and d at curb; compare to allowable.
4. **Select inlet and compute interception** — select type and dimensions; W/T for frontal/side split; compute Qi (§7.2); compute Qb = Q − Qi.
5. **Repeat for next inlet** downstream until low point; vary spacing with changing grades.

## Numeric Limits / Requirements / Recommendations

- **RECOMMENDED** Initial trial inlet spacing 300–500 ft on continuous grades `[HEC22 §7.4.2, p.116]`.
- **Minimum Tc = 5 minutes** for inlet drainage areas (Example 7.9 shows tc = 3.1 min → 5 min used) `[HEC22 §7.4.2, p.119]`.
- **Maintenance limitation** may govern spacing (Example 7.9: 360 ft max for maintenance) `[HEC22 §7.4.2, p.117]`.
- Flanking inlets are **required good practice** at sag points with no outlet except the drainage system `[HEC22 §7.4.3, p.120]`.
- Flanking inlets sized so that **depth at flanker = 63% of depth at low point** (gives equal flow distribution when identical-size inlets) `[HEC22 §7.4.3, p.120, Figure 7.19]`.
- AASHTO & HEC-22: sag vertical curve should maintain **≥ 0.3% grade within 50 ft of low point** `[HEC22 §7.4.4, p.122]`.
- Flanking inlets act as **safety relief** when primary sag inlet clogs — not the primary flow interceptors `[HEC22 §7.4.4, p.122]`.
- Median drop inlets: traffic-safe bar grates; downstream berm (figure 7.20) increases interception; berm freeboard ~**0.5 ft** `[HEC22 §7.5.1, pp.122, 124]`.
- Berm height computed from max ponding depth via weir eq. (Eq. 7.14) for 100% interception (Example 7.11: d = 0.55 ft + freeboard).
- For ditch bottom wider than inlet, use **Sx = 0.01** (small flat slope) for Eq. 7.6 side-flow — conservative `[HEC22 §7.5.1, p.124 note]`.
- Embankment inlets: used where no vegetative cover possible or concentrated flow — drain by downspout/chute/pipedrain `[HEC22 §7.5.2, p.125]`.
- **RECOMMENDED** Erosion mitigation at downdrain outlets: extend discharge point, graded rock, elbow/tee, energy dissipators (see HEC-14) `[HEC22 §7.5.2, p.125]`.

## Example Computations to Include

- **Example 7.9 — Inlet spacing on continuous grades** (pp.117–120). P-1-7/8-4 (2 ft × 3 ft) grate; 10-yr (0.1 AEP) storm; allowable spread 6.6 ft; curb height 0.5 ft; max spacing 360 ft (maintenance). Inlet #40 at station 20+00: Q = 3.32 cfs, Qi = 2.39 cfs, Qb = 0.93 cfs. Inlet #41 at 16+40: total Q = 2.74 cfs, Qi = 2.05 cfs, Qb = 0.69 cfs. Figure 7.18 shows the system geometry. Reproduce Table / final-solution box.
- **Example 7.10 — Flanking inlet spacing** (p.121). G1 = −2.5%, G2 = +2.5%, L = 500 ft, Sx = 0.02 → K = 100 ft/percent; d = 0.2 ft; X = 38.5 ft from sag. Flanker inlets located within 38.5 ft of the sag meet the design spread criterion.
- **Example 7.11 — Median ditch inlet** (pp.124–125). Trapezoidal ditch B=2 ft, n=0.03, z=6, SL=0.03, Q=9.9 cfs. P-1-7/8 grate 2×2 ft. E = 0.59, Qi = 5.8 cfs, Qb = 4.1 cfs. Berm height for 100% interception: d = 0.55 ft (plus freeboard).

## Tricky Points

- **Flanking inlet 63% rule** (p.120) is a convenient geometric derivation from the parabolic vertical curve — the inlets intercept half the design flow each when the primary clogs, so long as they are at 63% ponding depth of the low point.
- Eq. 7.22 constant **74** is in CU form (ft, ft/percent). SI equivalent and derivation reside in the source narrative; capture that the 74 is a derived combined constant.
- **K from Eq. 5.1 and Eq. 7.23 are identical**; cross-reference.
- Figure 7.18 shows an **asymmetric** inlet layout — 328 ft from the upstream high point to inlet 41, then 360 ft to inlet 40; show the maintenance-limited spacing as the binding constraint.
- For median-ditch grates, **Eo must be computed from channel geometry** (Eq. 7.25), not pavement-gutter geometry. Example 7.11 uses W/(B + d·z).
- Berm freeboard of 0.5 ft is a **starting value**, not a code minimum — tie to site momentum conditions.
- Embankment inlets section is deliberately brief in HEC-22 (refers to HEC-14 energy dissipator manual) — do NOT invent design procedure; cite HEC-14.

## Cross-Manual Notes

- SWM Ch.8 — PGCo SWM Ch.8 storm drain inlet spacing procedure mirrors this 5-step method; use the same Rational Method inputs.
- MDOT HDM Ch.5 — State highway inlet-spacing sheets follow this procedure; MDOT requires flanking inlets at sag inlets per this §7.4.3.
- MDOT HDM Ch.3 (and HEC-22 Ch.6) — Manning's equation for the trapezoidal median ditch (Eq. 7.24) uses the same form as HDM Ch.3.
- Embankment / downdrain detailing is covered in **HEC-14 (FHWA 2005)** and in MDOT HDM Ch.6 (energy dissipators) — flag this cross-reference for projects with cut/fill slopes.
- PGCo SWM §9 — stormwater quality / BMPs: median inlet berm backwater can be used to create a small retention pocket for quality credit; verify with DPIE before design.
