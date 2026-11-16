# HDM Ch.5 Part 2 Spec — Inlet Design (Types, Locations, Spacing, All Capacity Equations)

**PDF pages:** 149–158 | **Manual pages:** 5-11 to 5-20
**Output file this feeds:** `hdm/ch05b_inlet_design.md`
**One-line description:** Complete inlet selection and hydraulic design: four
inlet classes, mandatory locations, spacing methodology, and the 14 equations
(5.1–5.14) that compute interception for grate and curb-opening inlets on grade
and at sumps — including Table 5-2 splash-over velocities and Table 5-3 grate
opening ratios.

---

## Section List

- §5.3.3 Inlets (continued from Part 1)
  - A. General (p.5-11)
  - B. Types of Inlets (p.5-11 to 5-12)
    - Curb Opening Inlets (COG and COS)
    - Grate Inlets (incl. Reticuline WR/WRM/NR/MRM, Curved-Vane CV-S/CV-E)
    - Combination Inlets
    - Slotted Drain and Trench Drain Inlets
    - Curb Openings to Open Channels
  - C. Inlet Locations (p.5-12 to 5-13)
  - D. Spacing Process (p.5-13)
  - E. Grate Inlets on Grade — Eqs 5.1–5.6, Table 5-2, Fig 5-1 (p.5-13 to 5-15)
  - F. Grate Inlets in Sumps — Eqs 5.7, 5.8, Table 5-3, Fig 5-2 (p.5-16 to 5-17)
  - G. Curb-Opening Inlets on Grade — Eqs 5.9, 5.10, 5.11, Fig 5-3 (p.5-17 to 5-18)
  - H. Curb-Opening Inlets in Sumps — Eqs 5.12, 5.13, 5.14, Fig 5-4 (p.5-19 to 5-20)

---

## Equations Checklist (every one must appear with ALL variables + units)

### Eq. 5.1 — Frontal Flow Ratio [p.5-13]
```
E_o = Q_w / Q = 1 − (1 − W/T)^2.67
```
- E_o = ratio of frontal flow to total gutter flow (dimensionless)
- Q_w = flow in width W (ft³/s)
- Q = total gutter flow (ft³/s)
- W = width of depressed gutter or grate (ft)
- T = total spread of water in gutter (ft)

### Eq. 5.2 — Side Flow Ratio [p.5-14]
```
Q_s / Q = 1 − Q_w / Q = 1 − E_o
```
- Q_s = flow outside grate width (ft³/s)

### Eq. 5.3 — Frontal Flow Interception Ratio [p.5-14]
```
R_f = 1 − 0.09 (V − V_o)
```
- R_f = ratio of frontal flow intercepted to total frontal flow (= frontal-flow
  interception efficiency)
- V = velocity of flow in gutter (ft/s)
- V_o = gutter velocity at which splash-over first occurs (ft/s) — from Table 5-2
  or Fig 5-1

### Table 5-2 — Splash-Over Velocity Equations [p.5-14, verbatim]
V_o is a polynomial in grate length L (ft). Reproduce all seven rows:
| Grate | Typical bar spacing (in) | V_o equation |
|-------|--------------------------|--------------|
| Parallel Bars (P-1⅞) | 2.0 | V_o = 2.218 + 4.031L − 0.649L² + 0.056L³ |
| Parallel Bars (P-1⅛) | 1.2 | V_o = 1.762 + 3.117L − 0.451L² + 0.033L³ |
| Curved Vane | 4.5 | V_o = 1.381 + 2.78L − 0.300L² + 0.020L³ |
| 45° Tilt Bar | 4.0 | V_o = 0.988 + 2.625L − 0.359L² + 0.029L³ |
| Parallel Bars w/ Transverse Rods (P-1⅞-4) | 2.0 Parallel / 4.0 Transverse | V_o = 0.735 + 2.437L − 0.265L² + 0.018L³ |
| 30° Tilt Bar | 4.0 | V_o = 0.505 + 2.344L − 0.200L² + 0.014L³ |
| Reticuline | N/A | V_o = 0.030 + 2.278L − 0.179L² + 0.010L³ |

### Eq. 5.4 — Side Flow Interception Ratio [p.5-15]
```
R_s = 1 / [1 + (0.15 V^1.8 / (S_x · L^2.3))]
```
- R_s = side-flow interception efficiency
- V = gutter velocity (ft/s)
- S_x = cross slope (ft/ft)
- L = length of grate (ft)

### Eq. 5.5 — Efficiency of Grate [p.5-15]
```
E = R_f · E_o + R_s · (1 − E_o)
```

### Eq. 5.6 — Grate Interception Capacity on Grade [p.5-15]
```
Q_i = E · Q = Q · [R_f · E_o + R_s · (1 − E_o)]
```

### Eq. 5.7 — Grate Sump Capacity (Weir) [p.5-16]
```
Q_i = C_w · P · d^1.5
```
- C_w = 3.0 (weir coefficient)
- P = grate perimeter excluding bar widths and side against curb (ft)
- d = average depth across the grate = 0.5(d₁ + d₂), ft
- **Applicable only when d < 0.4 ft**
- When no curb opening present: use 75% of perimeter to compensate for clogging
- Combination inlets: use full perimeter (curb opening acts as factor of safety)

### Eq. 5.8 — Grate Sump Capacity (Orifice) [p.5-17]
```
Q_i = C_o · A_g · (2 g d)^0.5
```
- C_o = 0.67 (orifice coefficient)
- A_g = clear opening area of the grate (ft²); from total area × opening ratio
  per Table 5-3
- g = 32.2 ft/s²
- d = average depth across grate (ft)

### Table 5-3 — Opening Ratios [p.5-17, verbatim]
| Grate | Opening Ratio |
|-------|---------------|
| P-1⅞-4 | 0.8 |
| P-1⅞ | 0.9 |
| P-1⅛ | 0.6 |
| Reticuline | 0.8 |
| Curved vane | 0.35 |
| Tilt-bar | 0.34 |

### Eq. 5.9 — Curb-Opening Length for 100% Interception [p.5-17]
```
L_T = K · Q^0.42 · S_L^0.3 · [1 / (n · S_x)]^0.6
```
- L_T = curb-opening length required for 100% interception (ft)
- K = 0.6
- Q = gutter flow (ft³/s)
- S_L = longitudinal slope (ft/ft)
- n = Manning's roughness
- S_x = cross slope (ft/ft)
- Note: FHWA research indicates Eq. 5.9 overestimates capture; for 100% capture
  on grade follow FHWA-HRT-22-061 procedure.

### Eq. 5.10 — Curb-Opening Inlet Efficiency (Partial Length) [p.5-18]
```
E = 1 − (1 − L / L_T)^1.8
```
- L = actual curb-opening length (ft)

### Eq. 5.11 — Equivalent Cross Slope (Depressed Gutter) [p.5-18]
```
S_e = S_x + S'_w · E_o
```
- S'_w = (a / 12W) = S_w − S_x = cross slope of the gutter measured from the
  pavement cross slope (ft/ft)
- a = gutter depression (in)
- E_o = ratio of flow in depressed section to total gutter flow (Eq. 5.1)
- Use S_e in place of S_x in Eq. 5.9 for depressed curb-opening length.

### Eq. 5.12 — Depressed Curb-Opening Weir Capacity (Sump) [p.5-19]
```
Q_i = C_W · (L + 1.8 W) · d^1.5
```
- C_W = 2.3 (with depression)
- L = length of curb opening (ft)
- W = width of depression (ft)
- d = depth of water at curb from normal cross slope (ft); d = T·S_x for uniform
  gutter; d = a/12 + T·S_x for composite section
- Weir regime valid for D ≤ h + a (depth at curb ≤ opening height + depression)

### Eq. 5.13 — Weir Equation, Undepressed Curb Opening (Sump) [p.5-19]
```
Q_i = C_W · L · d^1.5
```
- C_W = 3.0 (without depression)
- Weir regime valid for d ≤ h

### Eq. 5.14 — Curb-Opening Orifice Capacity (Sump) [p.5-20]
```
Q_i = C_o · h · L · [2 g d_o]^0.5
```
- C_o = 0.67
- h = height of curb-opening orifice (ft)
- L = length of orifice opening (ft)
- d_o = effective head on center of orifice throat (ft) — depends on throat
  configuration per Fig 5-4:
  - Horizontal throat: d_o = d_i − (h/2)
  - Inclined throat: d_o = d_i − (h/2) · sin θ
  - Vertical throat: d_o = d_i
- d_i = depth at lip of curb opening = d + a/12 = T·S_x + a/12 (ft)
- Orifice regime when d > 1.4 h; transition for 1.0 h < d < 1.4 h

---

## Figures Needed (described in output)

- **Fig 5-1 Grate Inlet Frontal-Flow Interception Efficiency** [p.5-15] — HEC-22
  2009 Chart 5; abscissa = grate length L (ft), ordinate = splash-over velocity
  V_o (ft/s); separate curves per grate type; right panel gives R_f vs gutter
  velocity. Use when solving Eq. 5.3 graphically.
- **Fig 5-2 Grate Inlet in Sump Condition** [p.5-16] — depth-averaging sketch,
  d = 0.5(d₁ + d₂).
- **Fig 5-3 Curb Opening Inlet Geometry** [p.5-18] — defines S_x, S_w, W, a.
- **Fig 5-4 Throat Configuration of Curb Opening Inlets** [p.5-20] — three
  throat types (horizontal, inclined, vertical) with d_o formulas.

---

## Numeric Limits / Requirements Checklist

**§5.3.3.A–B Types (p.5-11 to 5-12)**
- **REQUIRED** — Bicycle-safe grates on bicycle-compatible roadways; ADA-compliant
  grates in pedestrian areas.
- **PROHIBITED** — Grate inlets at sag points except minor sag locations without
  debris potential; oversize (special-design) grates allowed at major sags with
  sufficient clogging capacity.
- **RECOMMENDED** — Combination inlets (curb + grate) at sags for additional
  capacity during plugging.
- **ALLOWABLE (design exception only)** — Slotted drain or trench drain inlets
  in the roadway.

**§5.3.3.C Inlet Locations (p.5-12 to 5-13)**
- **REQUIRED** — Inlets at all low points in the gutter grade.
- **REQUIRED** — Inlets upgrade of public road connections, bridges when 10-yr
  peak ≥ 1.0 cfs.
- **REQUIRED** — Inlets upstream of median breaks, driveways, curb-cut ramps,
  pedestrian crosswalks when 10-yr ≥ 1.0 cfs.
- **REQUIRED** — Inlets near downstream terminus of curb to keep 10-yr flow at
  end of curb ≤ 0.5 cfs.
- **REQUIRED** — Inlets in superelevation transitions 50–100 ft upgrade of the
  0% level section.
- **PROHIBITED** — Inlets in depressed curb sections (driveway/sidewalk ramps)
  unless at a sag.
- **PROHIBITED** — Inlet grates in pedestrian walking paths; if unavoidable, slot
  openings ≤ ½" wide, oriented perpendicular to foot traffic (Standard ADA
  Compliant Inlet).
- **RECOMMENDED (avoid)** — Grate inlets in travel lanes; if unavoidable use
  cast-iron grates.
- **RECOMMENDED (avoid)** — Grate inlets in turning / parking lanes with heavy
  truck traffic.
- **REQUIRED** — Concrete aprons around grate inlets if used in travel or turning
  lanes.

**§5.3.3.D Spacing Process (p.5-13)**
- **REQUIRED** — Space inlets from crest downgrade to sag; compute Q_i and
  subtract to find bypass carried to next inlet.
- **REQUIRED** — On-grade inlets: intercept **minimum 70%** of design flow without
  exceeding allowable spread.
- **REQUIRED** — Sump inlets: intercept **100%** of design flow without exceeding
  allowable spread; add flanking inlets per §5.2.4.
- **ALLOWABLE** — Methodology per HEC-22 (FHWA 2009), FHWA Hydraulic Toolbox, or
  other HHD-approved software.
- **REQUIRED** — Tabulate spacing per Figure 5-15 form or HHD-approved format.

**§5.3.3.E Grate on Grade (p.5-13 to 5-15)**
- **REQUIRED (computational rule)** — Capacity of combination inlet (curb + grate
  side-by-side) is computed neglecting the curb opening (= grate alone).
- Parallel-bar grates are most efficient on steep slopes but are not bicycle safe
  without transverse bars; reticuline and curved vane are bicycle safe.

**§5.3.3.F Grate in Sump (p.5-16)**
- **REQUIRED** — Assume 50% clogging when grate used at sag without curb opening
  (use 75% of perimeter in Eq. 5.7 per the bullet).
- **REQUIRED** — Flanking inlets may be required at sump; see §5.2.4.

**§5.3.3.G Curb-Opening on Grade (p.5-18)**
- **REQUIRED** — Local gutter depression a = 1.5 in for MDOT SHA standard
  curb-opening inlet design/evaluation (subject to change).

**§5.3.3.H Curb-Opening in Sump (p.5-19 to 5-20)**
- **REQUIRED** — Weir regime for depth ≤ 1.0 × h; orifice regime for depth > 1.4 × h;
  transition between 1.0 h and 1.4 h.
- **REQUIRED** — Local depression a = 1.5 in for weir-flow check and orifice-flow
  computation (same 1.5 in value; subject to change).

---

## Tricky Points

- **Table 5-2 polynomials** are from AASHTO 2014; L is grate length in ft.
  Preserve the signs and exponents exactly — all have the pattern
  a + bL − cL² + dL³ (minus on L², plus on L³).
- **Eq. 5.1 exponent 2.67** (NOT 2.67 as a typo for 8/3 = 2.667; it is reported
  in HEC-22 as 2.67 — keep literal).
- **Eq. 5.9's K = 0.6** is dimensional; do not substitute K = 0.6 without the
  exact units of Q (cfs), S_L (ft/ft), n, S_x (ft/ft); length L_T comes out in ft.
- **Eq. 5.11 variable name conflict**: S'_w is the gutter-depression cross slope
  measured *relative to* the pavement cross slope; do NOT confuse with S_w
  (total gutter cross slope) or S_e (equivalent cross slope). All three must be
  defined when the equation is used.
- **Eq. 5.14 three throat types** — each has a different d_o formula; always
  state which throat configuration the computation assumes.
- Section 5.3.3.D's "70% minimum interception on grade" is a REQUIRED
  design-level threshold; combined with "100% at sumps" it is the spacing
  bypass-flow rule that distinguishes HDM from HEC-22's more flexible guidance.
- The 1.5 in local depression value is explicitly tagged "subject to change"
  — flag this in the summary so future design manual updates can be checked.

## Cross-Manual Notes

- HEC-22 (FHWA 2009, 3rd ed.) — Chapter 4 (Pavement Drainage) is the parent
  source for Eqs 5.1–5.14 and Figure 5-1 (Chart 5). The 2024 HEC-22 4th edition
  retains these equations with minor notation changes; audit should note FHWA
  2024 HEC-22 Ch.4 for later cross-reference.
- SWM Ch.8 — PGCo storm drain / inlet sizing parallels (SWM may cite older
  HEC-22 forms). Flag the Eq. 5.9 K = 0.6 constant if SWM uses a different K.
- HDM Ch.3 §3.8.3 — Manning's n applied in Eq. 5.9 for pavement/gutter roughness
  (typically n = 0.016 for concrete gutter per standard practice).
- FHWA-HRT-22-061 — new (post-2022) procedure for 100% capture curb-opening
  length when Eq. 5.9 is too liberal.

## Word Budget

Target output `hdm/ch05b_inlet_design.md`: 2,000–2,500 words. The 14 equations
and 2 tables will dominate; compress prose on inlet-type narrative.
