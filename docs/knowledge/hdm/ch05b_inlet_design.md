# HDM Ch.5 — Inlet Design (Types, Locations, Spacing, Capacity Equations)
**Source:** `docs/manuals/MDOTSHADrainageManual.pdf`
**Pages:** 5-11 to 5-20 (PDF pages 149–158) — §5.3.3 Inlets (continued from the opening of §5.3.3.A on p.5-10)

## Overview
This slice covers inlet selection and hydraulic design for MDOT SHA storm drain systems: the four inlet classes, mandatory and preferred inlet locations, the downgrade spacing process (70% on-grade / 100% sump interception), and the capacity equations (Eqs. 5.1–5.14) for grate and curb-opening inlets on grade and in sumps. Tables 5-2 (splash-over velocities) and 5-3 (grate opening ratios) support the grate equations. Reviewers use it to check inlet type, location, interception efficiency, and the bypass carried to the next inlet. Equations derive from HEC-22 (FHWA 2009); Table 5-2 from AASHTO 2014.

---

## §5.3.3.A General (p.5-11)
- Inlets are sized and located to limit spread to the allowable widths for the design storm in §5.3.2 [HDM §5.3.3.A, p.5-11].
- **RECOMMENDED** — Grate inlets and the depression of curb-opening inlets should be located outside the through traffic lanes, to minimize vehicle shifting [HDM §5.3.3.A, p.5-11].
- **REQUIRED** — Bicycle-safe grates on bicycle-compatible roadways [HDM §5.3.3.A, p.5-11].
- **REQUIRED** — ADA-compliant grates in pedestrian areas ("use ADA compliant grates") [HDM §5.3.3.A, p.5-11].

## §5.3.3.B Types of Inlets (p.5-11 to 5-12)

| Class | Key points | Cite |
|-------|-----------|------|
| Curb-opening (COG, COS) | Opening in curb under a top slab. **Preferred at sags** (convey large water/debris volumes); viable alternative where grates are hazardous to pedestrians/bicyclists. Standard details exist for COG/COS, Shallow COG/COS, COG/COS Opening inlets, and modified W-beam guide rail with inlets. | p.5-11 |
| Grate | Opening in gutter covered by grate(s). Best on continuous grades; prone to debris clogging. Standard details: Reticuline (WR, WRM, NR, MRM) and Curved-Vane (CV-S, CV-E). Others only with Highway Hydraulics Division (HHD) approval. | p.5-11 |
| Combination | Curb opening + grate (curb opening upstream of, or adjacent to, grate). Gutter grade, cross slope, and proximity are significant selection factors. | p.5-11 |
| Slotted / trench drain | Slotted opening with bars perpendicular to opening; function as weirs. Intercept sheet flow, collect gutter flow (with/without curbs), retrofit for widening, reduce ponding/spread at grates. | p.5-11 |
| Curb openings to open channels | Same function as curb-opening inlets but discharge to open channels outside the roadway. Open-back curb openings (COG/COS opening) preferred. | p.5-12 |

Classified requirements:
- **RECOMMENDED (limit)** — Standard grate inlets at sags "should be limited" to minor sag points without debris potential [HDM §5.3.3.B, p.5-11]. **ALLOWABLE** — special-design (oversize) grates at major sags if sufficient clogging capacity is provided; otherwise flanking inlets are needed (§5.2.4) [HDM §5.3.3.B, p.5-11].
- **REQUIRED** — Grate inlets within the roadway shall be safely traversable by bicycles; does not apply where bicycles are prohibited (e.g., expressways) [HDM §5.3.3.B, p.5-11].
- **ALLOWABLE (with approval of HHD)** — Grates other than the standard Reticuline and Curved-Vane types [HDM §5.3.3.B, p.5-11].
- **RECOMMENDED** — Combination inlets at sags ("may be desirable") for added capacity if plugging occurs [HDM §5.3.3.B, p.5-11].
- **ALLOWABLE (design exception only)** — Slotted/trench drain inlets in the roadway; **RECOMMENDED** only where larger inlets will not fit or where sheet flow/large volumes must be intercepted (prone to clogging) [HDM §5.3.3.B, p.5-11].
- **REQUIRED** — Appropriate stabilization for the design storm for flows exiting curb openings to open channels [HDM §5.3.3.B, p.5-12].
- **RECOMMENDED (limit)** — Standard curb opening with no top slab or inlet depression "should be limited" to interchange-ramp locations where an inlet and pipe outfall are not feasible (collects debris/sediment, may cause premature pavement failure) [HDM §5.3.3.B, p.5-12].

## §5.3.3.C Inlet Locations (p.5-12 to 5-13)
Necessary locations regardless of drainage area:
- **REQUIRED** — At all low points in the gutter grade [p.5-12].
- **REQUIRED** — Upgrade of all public road connections and bridges where 10-yr peak flow ≥ 1.0 cfs [p.5-12].
- **REQUIRED** — Upstream side of a median break, driveway entrance, curb-cut ramp, or pedestrian crosswalk where 10-yr peak flow ≥ 1.0 cfs [p.5-12].
- **REQUIRED** — Near the downstream terminus of curb, placed to keep 10-yr peak flow at end of curb ≤ 0.5 cfs [p.5-12].
- **REQUIRED** — In superelevation transitions, approximately 50 to 100 ft upgrade of the level section (0% cross slope) [p.5-12].

Additional conditions (manual wording is "should"/"avoid" unless noted):
- Flanking inlets in sag vertical curves are standard practice; see §5.2.4 [p.5-12].
- **RECOMMENDED (against)** — Inlets should not be placed in a depressed curb section (driveway, sidewalk ramp) unless in a sag [p.5-12].
- **RECOMMENDED (against)** — Inlet grates should not be placed in pedestrian walking paths. **PROHIBITED** — if an inlet must be in a crosswalk/pedestrian pathway, grate openings may not exceed 1/2 in wide and must be oriented perpendicular to foot traffic (Standard ADA Compliant Inlet) [p.5-12].
- **RECOMMENDED** — Curb-opening inlets are the preferred type within the roadway [p.5-12].
- **RECOMMENDED (avoid)** — Grate inlets in travel lanes; if unavoidable, cast-iron grates should be used [p.5-12].
- **RECOMMENDED (avoid)** — Grate inlets in turning/parking lanes with anticipated heavy truck traffic [p.5-12].
- **REQUIRED** — Concrete aprons around grate inlets used in travel or turning lanes ("provide") [HDM §5.3.3.C, p.5-13].

## §5.3.3.D Spacing Process (p.5-13)
- Locate inlets from the crest and work downgrade to the sag. Design runoff may be taken as the maximum allowable flow in the curbed channel that meets the design frequency and allowable spread [p.5-13].
- **REQUIRED** — Spacing analysis "shall be designed" per the methodologies in this section, or **ALLOWABLE** — HEC-22 (FHWA 2009), FHWA Hydraulic Toolbox, or other software approved by HHD [p.5-13].
- Procedure: compute flow intercepted (Qi), subtract from total gutter flow to get bypass; add the bypass to the computed flow at the next inlet; the total **must be less than the maximum allowable flow** dictated by allowable spread [p.5-13].
- **REQUIRED** — Tabulate spacing in a format matching Figure 5-15 or another HHD-approved format [p.5-13].
- **REQUIRED** — On-grade inlets: place and size to intercept a **minimum of 70%** of design-storm flow without exceeding allowable spread [p.5-13].
- **REQUIRED** — Sump inlets: intercept **100%** of design-storm flow without exceeding allowable spread; place flanking inlets as needed per §5.2.4 [p.5-13].

## §5.3.3.E Grate Inlets on Grade (p.5-13 to 5-15)
Capacity depends on geometry, cross slope, longitudinal slope, total gutter flow, depth of flow, and pavement roughness; depth at the curb is the major factor. At low velocity all frontal flow is intercepted plus a small part of side flow; on steep slopes some frontal flow splashes over certain grates [p.5-13].

- **REQUIRED (computational rule)** — A combination inlet with curb opening and grate side-by-side is no better than the grate alone; capacity is computed by neglecting the curb opening [p.5-13].
- Parallel-bar grates are most efficient on steep slopes but are not bicycle safe without added transverse bars; reticuline and curved-vane are considered bicycle safe [p.5-14].

**Eq. 5.1 — Frontal Flow Ratio** [HDM Eq. 5.1, p.5-13]
```
E_o = Q_w / Q = 1 − (1 − W/T)^2.67
```
- E_o = ratio of frontal flow to total gutter flow (dimensionless)
- Q_w = flow in width W (ft³/s)
- Q = total gutter flow (ft³/s)
- W = width of depressed gutter or grate (ft)
- T = total spread of water in the gutter (ft)

**Eq. 5.2 — Side Flow Ratio** [HDM Eq. 5.2, p.5-14]
```
Q_s / Q = 1 − Q_w / Q = 1 − E_o
```
- Q_s = side flow, i.e., flow outside the grate width (ft³/s)

**Eq. 5.3 — Frontal Flow Interception Ratio** [HDM Eq. 5.3, p.5-14]
```
R_f = 1 − 0.09 (V − V_o)
```
- R_f = ratio of frontal flow intercepted to total frontal flow (= frontal-flow interception efficiency)
- V = velocity of flow in the gutter (ft/s); for Fig. 5-1, V is total gutter flow divided by the area of flow
- V_o = gutter velocity where splash-over first occurs (ft/s); from Table 5-2 or Fig. 5-1

**Table 5-2: Splash-Over Velocity Equations** (from AASHTO 2014) [HDM Table 5-2, p.5-14]. L = grate length (ft); V_o in ft/s.

| Grate Configuration | Typical Bar Spacing (in.) | Splash-Over Velocity Equation |
|---------------------|---------------------------|-------------------------------|
| Parallel Bars (P-1⅞) | 2.0 | V_o = 2.218 + 4.031L − 0.649L² + 0.056L³ |
| Parallel Bars (P-1⅛) | 1.2 | V_o = 1.762 + 3.117L − 0.451L² + 0.033L³ |
| Curved Vane | 4.5 | V_o = 1.381 + 2.78L − 0.300L² + 0.020L³ |
| 45° Tilt Bar | 4.0 | V_o = 0.988 + 2.625L − 0.359L² + 0.029L³ |
| Parallel Bars with Transverse Rods (P-1⅞-4) | 2.0 Parallel / 4.0 Transverse | V_o = 0.735 + 2.437L − 0.265L² + 0.018L³ |
| 30° Tilt Bar | 4.0 | V_o = 0.505 + 2.344L − 0.200L² + 0.014L³ |
| Reticuline | N/A | V_o = 0.030 + 2.278L − 0.179L² + 0.010L³ |

**Eq. 5.4 — Side Flow Interception Ratio** [HDM Eq. 5.4, p.5-15]
```
R_s = 1 / [1 + (0.15 V^1.8 / (S_x · L^2.3))]
```
- R_s = ratio of side flow intercepted to total side flow (side-flow interception efficiency)
- V = velocity of flow in the gutter (ft/s)
- S_x = cross slope (ft/ft)
- L = length of the grate (ft)

**Eq. 5.5 — Efficiency of Grate** [HDM Eq. 5.5, p.5-15]
```
E = R_f · E_o + R_s · (1 − E_o)
```
- E = grate interception efficiency (dimensionless); other terms per Eqs. 5.1, 5.3, 5.4

**Eq. 5.6 — Grate Interception Capacity on Grade** [HDM Eq. 5.6, p.5-15]
```
Q_i = E · Q = Q · [R_f · E_o + R_s · (1 − E_o)]
```
- Q_i = intercepted flow (ft³/s); Q = total gutter flow (ft³/s)

**Fig. 5-1 — Grate Inlet Frontal-Flow Interception Efficiency** (from HEC-22 2009, Chart 5) [HDM Fig. 5-1, p.5-15]. Graphical solution of Eq. 5.3. Left panel: abscissa = grate length L (ft, 0–4+), ordinate = splash-over velocity V_o (ft/s, 0–13), one curve per grate type (P-1⅞, P-1⅛, P-1⅛-4/P-1⅞-4, Curved Vane, 30° Tilt Bar, 45° Tilt Bar, Reticuline). Right panel: abscissa = R_f (0–1.0) with diagonal lines for gutter velocity V (1–15 ft/s). Use: enter L, read V_o, then carry horizontally to the line for V and read R_f. Printed example: Reticuline, L = 3 ft, V = 8 ft/s gives R_f = 0.81.

## §5.3.3.F Grate Inlets in Sumps (p.5-16 to 5-17)
- Curb openings are generally preferred at sags, but grates can be used. Grates without a curb opening are acceptable at minor sags with limited debris (example: a ramp joining a main line). Curb opening plus grate preferred at sags where debris is likely. At major sags (e.g., divided high-speed highways) a curb-opening inlet is preferable to a grate for hydraulic capacity and debris handling [p.5-16].
- **RECOMMENDED** — "Good practice" to assume half the grate is clogged with debris [p.5-16].
- Flanking inlets may be necessary; see §5.2.4 [p.5-16].
- A grate in a sag acts as a weir up to a depth that depends on grate size, and as an orifice at greater depths; larger grates stay weirs to greater depths [p.5-16].

**Eq. 5.7 — Grate Capacity as Weir** [HDM Eq. 5.7, p.5-16]
```
Q_i = C_w · P · d^1.5
```
- Q_i = interception capacity (ft³/s)
- C_w = 3.0, weir coefficient
- P = perimeter of grate excluding bar widths and side against curb (ft)
- d = average depth across the grate = 0.5(d₁ + d₂) (ft) (Fig. 5-2)
- Limits: applicable **only when d < 0.4 ft**; **REQUIRED** — when no curb opening is present, use 75% of grate perimeter to compensate for clogging; **REQUIRED** — combination inlets are designed with the full perimeter (curb opening treated as a factor of safety) [p.5-16].

**Fig. 5-2 — Grate Inlet in Sump Condition** [HDM Fig. 5-2, p.5-16]. Section sketch of a sloped grate beside a curb: d₂ = depth at curb side, d₁ = depth at far side, d = (d₁ + d₂)/2.

**Eq. 5.8 — Grate Capacity as Orifice** [HDM Eq. 5.8, p.5-17]
```
Q_i = C_o · A_g · (2 g d)^0.5
```
- Q_i = interception capacity (ft³/s)
- C_o = 0.67, orifice coefficient
- A_g = clear opening area of the grate (ft²) = total area × opening ratio (Table 5-3)
- g = 32.2 ft/s²
- d = average depth across the grate = 0.5(d₁ + d₂) (ft)

**Table 5-3: Opening Ratios for Various Grate Types** (from HEC-22, 2009) [HDM Table 5-3, p.5-17]

| Grate | Opening Ratio |
|-------|---------------|
| P-1⅞-4 | 0.8 |
| P-1⅞ | 0.9 |
| P-1⅛ | 0.6 |
| Reticuline | 0.8 |
| Curved vane | 0.35 |
| Tilt-bar | 0.34 |

## §5.3.3.G Curb-Opening Inlets on Grade (p.5-17 to 5-18)
Effective where depth at the curb is sufficient; relatively free of clogging and low interference with traffic; viable alternative to grates in traffic lanes or where hazardous to pedestrians/bicyclists [p.5-17].

**Eq. 5.9 — Curb-Opening Length for 100% Interception** [HDM Eq. 5.9, p.5-17]
```
L_T = K · Q^0.42 · (S_L)^0.3 · [1 / (n · S_x)]^0.6
```
- L_T = curb-opening length required to intercept 100% of gutter flow (ft)
- K = 0.6 (U.S. customary; Q in ft³/s, S_L and S_x in ft/ft, L_T in ft)
- Q = gutter flow (ft³/s)
- S_L = longitudinal slope (ft/ft)
- n = Manning's roughness coefficient of the pavement/gutter
- S_x = cross slope (ft/ft)

Caveat [HDM §5.3.3.G, p.5-18]: FHWA research indicates Eq. 5.9 generally **overestimates** the flow accepted by the inlet (i.e., optimistic). Where 100% capture on grade is needed, designers "should consider" the process in FHWA-HRT-22-061 for minimum curb-opening length.

**Eq. 5.10 — Curb-Opening Inlet Efficiency (shorter than L_T)** [HDM Eq. 5.10, p.5-18]
```
E = 1 − (1 − L / L_T)^1.8
```
- E = interception efficiency (dimensionless)
- L = actual curb-opening length (ft)
- L_T = from Eq. 5.9 (ft)

**Eq. 5.11 — Equivalent Cross Slope (depressed gutter / composite gutter)** [HDM Eq. 5.11, p.5-18]
```
S_e = S_x + S'_w · E_o
```
- S_e = equivalent cross slope (ft/ft); substitute S_e for S_x in Eq. 5.9 to get L_T for depressed curb openings
- S_x = pavement cross slope (ft/ft)
- S'_w = (a / 12W) = S_w − S_x = cross slope of the gutter measured from the pavement cross slope (ft/ft); S_w = total gutter cross slope
- a = gutter depression (in.) (Fig. 5-3)
- W = width of depression (ft)
- E_o = ratio of flow in the depressed section to total gutter flow, set by the gutter configuration upstream of the inlet (Eq. 5.1)

**Fig. 5-3 — Curb Opening Inlet Geometry** [HDM Fig. 5-3, p.5-18]. Cross-section defining pavement cross slope S_x, gutter cross slope S_w, depression width W, and depression depth a (dashed line = extension of pavement slope).

- **REQUIRED** — Design and evaluation of MDOT SHA standard curb-opening inlets "will be performed" using a local gutter depression **a = 1.5 in.** The manual states this value **is subject to change** — recheck against future HDM revisions [HDM §5.3.3.G, p.5-18].

## §5.3.3.H Curb-Opening Inlets in Sumps (p.5-19 to 5-20)
Capacity depends on water depth at the curb, opening length, and opening height h. The inlet is a **weir** for depths up to the opening height, an **orifice** at depths greater than 1.4h, and in **transition** between 1.0h and 1.4h [HDM §5.3.3.H, p.5-19].

**Eq. 5.12 — Depressed Curb-Opening Weir** [HDM Eq. 5.12, p.5-19]
```
Q_i = C_W · (L + 1.8 W) · d^1.5
```
- Q_i = interception capacity (ft³/s)
- C_W = 2.3 (with depression)
- L = length of curb opening (ft)
- W = width of depression (ft)
- d = depth of water at curb measured from the normal cross slope (ft): d = T·S_x for a uniform gutter; d = a/12 + T·S_x for a composite section (T = spread, ft)
- Validity: depths at the curb ≤ opening height plus depression (D ≤ h + a).

**Eq. 5.13 — Undepressed Curb-Opening Weir** [HDM Eq. 5.13, p.5-19]
```
Q_i = C_W · L · d^1.5
```
- C_W = 3.0 (without depression)
- Validity: d ≤ h.

**Eq. 5.14 — Curb-Opening Orifice** [HDM Eq. 5.14, p.5-20]
```
Q_i = C_o · h · L · [2 g (d_o)]^0.5
```
- Q_i = interception capacity (ft³/s)
- C_o = 0.67, orifice coefficient
- h = height of curb-opening orifice (ft)
- L = length of orifice opening (ft)
- g = 32.2 ft/s²
- d_o = effective head at the center of the orifice throat (ft); the depth at the inlet includes any gutter depression
- Applies at depths greater than about 1.4h [p.5-20].

**Fig. 5-4 — Throat Configuration of Curb Opening Inlets** [HDM Fig. 5-4, p.5-20]. State the throat type assumed in every computation:

| Throat | d_o |
|--------|-----|
| a. Horizontal | d_o = d_i − (h/2) |
| b. Inclined (angle θ, h measured along the inclined throat) | d_o = d_i − (h/2) sin θ |
| c. Vertical | d_o = d_i |

d_i = depth at the lip of the curb opening (ft) = d + a/12 = T·S_x + a/12 (a = local depression). Verified on p.5-21, where the variable list for Eq. 5.14 continues: d_o = effective head on the center of the orifice throat, ft (see Fig. 5-5 for a grate-inlet sump sketch referenced by the manual); d_i = depth at lip of curb opening, ft.

- **REQUIRED** — Local depression a = 1.5 in. (same standard value, subject to change) for curb-opening evaluation per §5.3.3.G (see p.5-18) [spec-listed for weir check and orifice computation].

## Allowable / Required / Prohibited Summary

**REQUIRED**
- Bicycle-safe grates on bicycle-compatible roadways; ADA-compliant grates in pedestrian areas [p.5-11].
- Inlets at all low points; upgrade of public road connections/bridges and upstream of median breaks, driveways, curb ramps, crosswalks when 10-yr Q ≥ 1.0 cfs; 10-yr flow at end of curb ≤ 0.5 cfs; superelevation transitions 50–100 ft upgrade of level section [p.5-12].
- Concrete aprons around grate inlets in travel/turning lanes [p.5-13].
- On-grade inlets intercept ≥ 70%; sump inlets intercept 100%; both within allowable spread [p.5-13].
- Spacing analysis per this section/HEC-22/approved software; tabulate per Fig. 5-15 or HHD-approved format [p.5-13].
- Combination inlet (side-by-side) computed as grate only [p.5-13].
- Eq. 5.7: d < 0.4 ft; 75% perimeter without curb opening; full perimeter for combination inlets [p.5-16].
- Local gutter depression a = 1.5 in. (subject to change) [p.5-18].
- Stabilization of flow exiting curb openings to open channels [p.5-12].

**ALLOWABLE**
- Oversize special-design grates at major sags with adequate clogging capacity [p.5-11].
- Non-standard grates with HHD approval [p.5-11].
- Slotted/trench drains in the roadway by design exception only [p.5-11].
- HEC-22 methods, FHWA Hydraulic Toolbox, other HHD-approved software [p.5-13].

**RECOMMENDED**
- Curb-opening inlets as preferred in-roadway type and at sags [p.5-11, 5-12].
- Combination inlets at sags [p.5-11].
- Grates/depressions outside through lanes [p.5-11].
- Assume 50% grate clogging at sag grates ("good practice") [p.5-16].
- Consider FHWA-HRT-22-061 for 100% on-grade curb-opening length [p.5-18].
- Cast-iron grates if grates are unavoidable in travel lanes [p.5-12].

**PROHIBITED / AVOID**
- Grate openings > 1/2 in. in pedestrian pathways/crosswalks; grates should not be in walking paths [p.5-12].
- Inlets in depressed curb sections (driveway/ramp) unless in a sag (manual: "should not") [p.5-12].
- Grates in travel lanes and in turning/parking lanes with heavy trucks (avoid) [p.5-12].
- Standard grates at sags except minor sags with no debris potential (manual: "should be limited") [p.5-11].
- Standard curb opening without top slab/depression outside interchange ramps (manual: "should be limited") [p.5-12].

## Cross-Manual Notes
- **HEC-22 (FHWA 2009, 3rd ed.)** — Parent source for Eqs. 5.1–5.14, Fig. 5-1 (Chart 5), and Table 5-3. The 2024 4th edition (HEC22 Ch.4, pavement drainage) retains these with minor notation changes; compare when cross-referencing.
- **SWM Ch.8** — PGCo storm drain/inlet sizing; check whether SWM uses a different K than 0.6 in the curb-opening length equation, and whether DPIE standards govern for county-maintained roads.
- **HDM Ch.3** — Manning's n for gutter roughness in Eq. 5.9 is not stated on pp.5-11 to 5-20; the manual does not fix a value in §5.3.3. For pipe Manning's n in storm drain sizing, §5.3.4.B (p.5-21) directs to Table 4-13. For gutter n, use HEC-22 / AASHTO guidance applicable to the pavement type.
- **HDM §5.2.4** — Flanking inlets at sags; **§5.3.2 / Table 5-1** — allowable spread; **Fig. 5-15** — inlet spacing form.
- **FHWA-HRT-22-061** — Post-2022 procedure for 100% capture curb-opening length.

## Key Points / Notes
- Eq. 5.1 exponent is the literal 2.67 (not 8/3).
- Table 5-2 polynomials all take the form a + bL − cL² + dL³ (L in ft); the source PDF shows plus signs on the L³ term in every row.
- Three similar symbols in Eq. 5.11: S_w (total gutter cross slope), S'_w = S_w − S_x = a/12W, and S_e (equivalent cross slope). Do not interchange.
- 70% on-grade / 100% sump interception is a firm HDM design-level threshold, stricter than HEC-22's flexible guidance.
- Eq. 5.9 is flagged by FHWA as overestimating capture (unconservative for 100% capture).
- Combination inlets: grate alone on grade; full grate perimeter in sump (curb opening = factor of safety).
- Local depression a = 1.5 in. is tagged "subject to change."
- Regime thresholds for curb-opening sump inlets are 1.0h and 1.4h; for grate sump weir flow the limit is d < 0.4 ft.
