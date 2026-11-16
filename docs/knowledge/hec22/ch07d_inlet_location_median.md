# HEC22 Ch.7d — Inlet Location, Flanking, Median & Embankment Inlets
**Source:** `docs/manuals/hif24006.pdf`
**Pages:** 115–125 (manual) · PDF pp. 147–157
**Section range:** §7.4 – §7.5.2

## Overview
Covers where inlets go (§7.4) and how they are used outside the main travel lanes (§7.5). §7.4 sets the fixed-location inlets dictated by roadway geometry, the five-step procedure for spacing inlets on continuous grades (Example 7.9), flanking inlets at sags (Eqs. 7.22–7.23, Example 7.10), and the spread-control issue near a sag. §7.5 covers median and roadside ditch drop inlets (Eqs. 7.24–7.25, Example 7.11) and embankment inlets/downdrains. It builds on interception equations in §7.2 (on-grade, ch07b), sag capacity in §7.3 (ch07c), and spread/gutter-flow equations in Ch.5. Used by designers laying out storm drain inlets and checking spread, bypass, and sag safety relief.

Documents needed for inlet location design `[HEC22 §7.4, p.115]`: plan sheets outlining drainage areas, road profiles, typical cross-sections, grading cross-sections, superelevation diagrams, contour maps.

---

## §7.4.1 Geometric Controls — Fixed-Location Inlets `[HEC22 §7.4.1, p.115]`
**REQUIRED** — mark these on plans before any discharge, spread, capacity, or bypass computations. Inlets go:
- At all low points in the gutter grade.
- Immediately up-gradient of median breaks, entrance/exit ramp gores, crosswalks, and street intersections (i.e., any location where water could flow onto the roadway).
- Immediately up-gradient of bridges (prevent pavement drainage onto bridge decks).
- Immediately down-gradient of bridges (intercept bridge deck drainage).
- Immediately up-gradient of cross-slope reversals.
- Immediately up-gradient from pedestrian crosswalks.
- At the end of channels in cut sections.
- On side streets immediately up-gradient from intersections.
- Behind curbs, shoulders, or sidewalks (to drain low areas).

Extraneous drainage: place roadside channels or inlets to intercept runoff from areas draining toward the roadway (cut slopes, side streets, adjacent areas). **RECOMMENDED** — intercept large areas behind the curb before they reach the roadway/gutter; curbed pavement sections and pavement drainage inlets are inefficient for extraneous drainage `[HEC22 §7.4.1, p.115; §7.4.2, p.116]`.

---

## §7.4.2 Inlet Spacing on Continuous Grades `[HEC22 §7.4.2, pp.115–120]`
- Allowable spread drives spacing between geometrically-required inlets. The upstream inlet's interception capacity sets the initial spread (bypass) at the next downstream inlet; spread grows downstream. The next inlet is located at or before the point where gutter spread reaches the design spread `[HEC22 §7.4.2, p.115]`.
- Spacing is a function of upstream bypass flow, tributary drainage area, and gutter/roadway cross slope `[HEC22 §7.4.2, p.115]`.
- **ALLOWABLE** — uniform design spacing if the drainage area is pavement only or has reasonably uniform runoff characteristics and is rectangular; Tc assumed the same for all inlets `[HEC22 §7.4.2, pp.115–116]`.
- Flatter grade: inlets closer (spread would exceed allowable); steeper grade: longer spacing (more gutter capacity). Agencies may impose maintenance spacing limits `[HEC22 §7.4.2, p.117]`.
- Document calculations (spreadsheet or software) to support independent review `[HEC22 §7.4.2, p.116]`.

### Five-Step Procedure `[HEC22 §7.4.2, pp.116–117]`
1. **Plan the design sequencing.**
   - Confirm design criteria: design frequency, allowable spread, maximum inlet spacing.
   - Mark plans with geometric-control inlet locations (§7.4.1).
   - Start at a high point at one end of the job and progress toward the low point; then start at the next high point and work backward toward the same low point.
   - Select a trial drainage area and inlet location below the high point and outline on plan. **RECOMMENDED** initial trial ≈ 300 to 500 ft long (depending on drainage area width) `[HEC22 §7.4.2, p.116]`. Include any area that may drain over the curb onto the roadway; where practical intercept large areas behind the curb before reaching the roadway.
2. **Calculate the gutter discharge.**
   - Describe proposed inlets by number and station; compute drainage area to the inlet.
   - Determine C, tc, and intensity (Ch.4); note the minimum tc applicable to the project.
   - Compute design flow using Rational Method or other appropriate Ch.4 method.
3. **Estimate spread.**
   - From the profile: gutter longitudinal slope SL at the inlet (include superelevation).
   - From the cross-section: Sx and grate/gutter width W.
   - Total gutter flow = step 2 flow + bypass from the up-gradient inlet (none for the most up-gradient inlet).
   - Determine spread T and depth at curb using Ch.5 methods.
   - Compare T with allowable spread and curb depth with actual curb height. If near allowable spread and curb depth < curb height, go to step 4; otherwise move the inlet (lengthen the distance to expand the drainage area / increase spread; shorten to decrease), and repeat steps 2–3.
4. **Select inlet and compute interception.**
   - Select type (grate, curb-opening, combination) and dimensions.
   - For grate/combination inlets compute W/T to start the frontal vs. side flow computation.
   - Compute intercepted flow Qi using §7.2 tools; compute bypass Qb.
5. **Repeat steps 2–4** for each subsequent inlet down-gradient until the low point is reached. For long constant-gradient stretches a uniform spacing of a single inlet type/size is desirable `[HEC22 §7.4.2, p.117]`.

### Equations used in Example 7.9 (defined in Ch.5 / §7.2; forms as applied)
```
Q  = C·i·A / Ku                                     (Rational Method; Ku = 1 CU for A in ac, i in in/h)
T  = [ Q·n / (Ku · Sx^1.67 · SL^0.5) ]^0.375         (Eq. 5.4; Ku = 0.56 CU)
V  = (Ku/n) · SL^0.5 · Sx^0.67 · T^0.67              (Eq. 5.3; Ku = 1.11 CU)
Eo = 1 − (1 − W/T)^2.67                              (Eq. 7.3, uniform gutter)
Rf = 1.0 when approach velocity V < splash-over velocity (Eq. 7.5)
Rs = 1 / [1 + (Ku · V^1.8) / (Sx · L^2.3)]           (Eq. 7.6; Ku = 0.15 CU)
Qi = Q · [ Rf·Eo + Rs·(1 − Eo) ]                     (Eq. 7.9)
Qb = Q − Qi
```
- Q = gutter flow (ft³/s); T = spread (ft); d = T·Sx = depth at curb (ft); n = Manning n; Sx = cross slope (ft/ft); SL = longitudinal slope (ft/ft); W = grate width (ft); L = grate length (ft); V = gutter velocity (ft/s); Eo = frontal flow ratio; Rf = frontal flow interception efficiency; Rs = side flow interception efficiency.
- Ku constants as applied in Example 7.9 (CU): 0.56 (Eq. 5.4), 1.11 (Eq. 5.3), 0.15 (Eq. 7.6), 1 (Rational). SI values are in the source chapters for those equations (Ch.5, §7.2), not restated on pp.115–125.

### Example 7.9 — Inlet Spacing on Continuous Grades `[HEC22 §7.4.2, pp.117–120]`
**Objective:** maximum design inlet spacing for a 2 ft × 3 ft (0.61 m × 0.91 m) P-1-7/8-4 grate.
- Given: n = 0.016; Sx = 0.04; SL = 0.03; W = 2.0 ft; curb height h = 0.5 ft (0.15 m).
- Design criteria: allowable spread 6.6 ft (2.0 m); design storm 0.1 AEP (10-yr); minimum tc = 5 min; maximum inlet spacing (maintenance) = 360 ft (110 m) `[p.117]`.
- System geometry (Figure 7.18, p.118): typical section 32.9 ft half-width each direction with 6 in curb; cross slopes 2% (lane) and 4% (gutter/shoulder zone); roadway slope ≈ 3%; inlet 40 at sta 20+00; inlet 41 at sta 16+40 (360 ft from 40); inlet 42 at sta 13+12 (328 ft from 41); 43 access hole and 44 outlet to Ditch B (55.8 ft, 45°). 1V:2H cut, 1V:3H fill.

| Step | Inlet #40 (sta 20+00) `[p.119]` | Inlet #41 (sta 16+40) `[pp.119–120]` |
|------|--------------------------------|-------------------------------------|
| 1 | Drainage area: 42.7 ft wide roadway × 656 ft long; top of basin at sta 26+56 | — |
| 2 | A = (656)(42.7)/43,560 = 0.64 ac; C = 0.73; tc = 3.1 min -> use 5 min minimum; i = 7.1 in/h (IDF); Q = CiA/Ku = (0.73)(7.1)(0.64)/1 = 3.32 ft³/s | A = (360)(42.7)/43,560 = 0.35 ac; C = 0.73; tc = 1.7 min -> use 5 min; i = 7.1 in/h; Q = 1.81 ft³/s; total Q = 0.93 + 1.81 = 2.74 ft³/s |
| 3 | T = [(3.32)(0.016)/((0.56)(0.04)^1.67(0.03)^0.5)]^0.375 = 5.99 ft (< 6.6 ft allowable); d = (5.99)(0.04) = 0.24 ft (< 0.5 ft curb) | T = 5.6 ft (< allowable); d = 0.22 ft (< curb height) |
| 4 | P-1-7/8-4 grate 2 ft × 3 ft; W/T = 2/5.99 = 0.33; Eo = 1 − (1 − 0.33)^2.67 = 0.66; V = {1.11/0.016}(0.03)^0.5(0.04)^0.67(1.83)^0.67 = 4.61 ft/s [as printed in the manual; T = 5.99 ft elsewhere in the example, so the 1.83 term appears to be a source error]; Rf = 1.0; Rs = 1/[1 + (0.15)(4.6)^1.8/((0.04)(3)^2.3)] = 0.18; Qi = 3.32[(1.0)(0.66) + (0.18)(1 − 0.66)] = **2.39 ft³/s**; Qb = 3.32 − 2.39 = **0.93 ft³/s** | Same grate; Qi = **2.05 ft³/s**; Qb = 2.74 − 2.05 = **0.69 ft³/s** |

- **Solution:** spacing on this continuous grade is limited by the 360 ft (110 m) maintenance limitation; spread and depth are below allowable spread and curb height `[HEC22 §7.4.2, p.120]`.
- Minimum tc = 5 min is a design criterion stated in the example (computed tc of 3.1 and 1.7 min replaced by 5 min) `[HEC22 §7.4.2, pp.117, 119–120]`; the text says only "note the minimum time of concentration applicable to the project" `[p.116]` — confirm the agency value (PGCo SWM / MDOT HDM).
- Source typo to note: inlet 41 depth is shown as "(5.6)(0.4) = 0.22 ft"; Sx is 0.04, so (5.6)(0.04) = 0.22 ft.

---

## §7.4.3 Flanking Inlets `[HEC22 §7.4.3, pp.120–121]`
- Low (sag) points need inlets. **RECOMMENDED** (good engineering practice): flanking inlets on one or both sides of a low-point inlet in a sag area that has no outlet except through the drainage system `[p.120]`.
- Purpose: relieve the low-point inlet if clogged, or reduce spread at the sag (Figure 7.19).
- **REQUIRED sizing intent:** locate and size flanking inlets to receive the design flow when the primary inlet at the bottom of the sag is clogged without exceeding allowable spread `[p.120]`.
- Flanking inlets of the same dimension as the primary inlet each intercept one-half the design flow when located so ponding depth at the flanker = **63 percent** of ponding depth at the low point `[HEC22 §7.4.3, p.120, Figure 7.19]`.
- If flankers differ from the primary inlet, estimate ponding depths from inlet performance to determine flanker capacity at the desired depths (AASHTO 2014) `[p.120–121]`.

### Equation (7.22) — Flanking inlet distance from sag `[p.121]`
```
X = (74 · d · K)^0.5
```
- X = maximum distance from bottom of sag to flanking inlet, ft (m)
- d = depth of water over inlet in bottom of sag, ft (m)
- K = vertical curve constant, ft/percent (m/percent)
- The constant 74 is a combined embedded constant (CU form, ft and ft/percent); the source gives no separate Ku and no SI form for this equation.

### Equation (7.23) — Vertical curve constant `[p.121]`
```
K = L / (G2 − G1)
```
- L = horizontal length of vertical curve, ft (m)
- G1, G2 = approach grades, percent
- Same K definition as Eq. 5.1 (Ch.5); identical form.
- **ALLOWABLE (limit):** AASHTO geometric policy sets maximum K values by design speed and a maximum of **167 ft/percent (50 m/percent)** considering drainage (AASHTO 2018; 23 CFR 625.3(b), 625.4(a)) `[HEC22 §7.4.3, p.121]`.

### Example 7.10 — Flanking Inlet Spacing `[HEC22 §7.4.3, p.121]`
Sag vertical curve at an underpass on a 4-lane divided highway; allowable spread = within shoulder width 9.84 ft (3.0 m). G1 = −2.5%, G2 = +2.5%, L = 500 ft (150 m), Sx = 0.02 ft/ft.
1. K = 500/(2.5 − (−2.5)) = **100 ft/percent**
2. d = Sx·T = (0.02)(9.84) = **0.2 ft**
3. X = ((74)(0.2)(100))^0.5 = **38.5 ft (11.7 m)**

**Solution:** flanker inlets within 38.5 ft from the sag meet the design spread criterion.

---

## §7.4.4 Spread in a Sag Curve `[HEC22 §7.4.4, p.122]`
- Near the sag, longitudinal slope decreases, so spread increases for any flow. Except where inlets are clogged, spread on the low-gradient approach tends to become the critical criterion rather than sag inlet interception capacity.
- **RECOMMENDED** (AASHTO 2018): maintain a gradient of **0.3 percent within 50 ft** of the level point (low point) to provide adequate drainage. Inlet locations may be adjusted to avoid excessive sag spread.
- Inlets may also be appropriate between the flanking inlets and the ends of the vertical curve.
- For major sag points, flanking inlets are a **safety factor** (assist the sag-point inlet if it clogs), not the primary means of intercepting flow.

---

## §7.5 Median and Embankment Inlets `[HEC22 §7.5, p.122]`
Inlets are needed in medians and to protect embankments, for water removed from locations other than the main road surface but within the corridor. Uses Ch.7 principles plus the additional considerations below.

## §7.5.1 Median and Roadside Ditch Inlets `[HEC22 §7.5.1, pp.122–125]`
### Siting and safety `[pp.122–123]`
- Place inlets in medians and roadside ditches to remove erosive water; at the intersection of cut and fill slopes in roadside ditches (prevent erosion downstream of cut sections); and to remove water from the corridor without crossing the roadway surface.
- Pipe culverts under one roadway and cross-drainage culverts that are not continuous across the median can also redirect flow out of a median ditch.
- **RECOMMENDED** roadside safety: drop inlets flush with ditch bottom; traffic-safe bar grates on pipe ends (Figure 7.20 shows a traffic-safe median drop inlet with a downstream berm; berm shown with 4 ft crest and 1:8 (typ) side slopes).
- Where practical, continuous cross-drainage structures across the median reduce clogging and erosion versus non-continuous ones.
- Paving around ditch drop inlets helps prevent erosion and may marginally increase interception by accelerating flow.
- Culverts used to collect median flow generally need more water depth to intercept than drop inlets; no test results exist for grates on culvert inlets (little effect expected) `[p.123]`.

### Equation (7.24) — Manning's equation (open channel) `[p.123]`
```
Q = (Ku / n) · A · R^0.67 · SL^0.5
```
- Q = discharge, ft³/s (m³/s)
- **Ku = 1.49 (CU), 1.0 (SI)**
- n = Manning's roughness (hydraulic resistance)
- A = cross-sectional flow area, ft² (m²)
- R = hydraulic radius = flow area / wetted perimeter, ft (m)
- SL = bed slope, ft/ft (m/m)
- Channel flow in ditches is covered in Ch.6 (Eqs. 6.7–6.9 for trapezoidal A, P, R used in Example 7.11).

### Equation (7.25) — Frontal flow ratio, trapezoidal channel `[p.123]`
```
Eo = W / (B + d·z)
```
- Eo = ratio of frontal to total flow
- W = inlet width, ft (m)
- B = bottom width of trapezoidal channel, ft (m)
- d = flow depth in channel, ft (m)
- z = channel side slope (1:z)
- Compute Eo from channel geometry, not pavement-gutter geometry.

### Interception and berms `[pp.123–124]`
- Interception depends on frontal/side flow capture per §7.2.1 (grate at curb), plus approach depth/velocity and inlet dimensions.
- Side flow slope (for Rs): if ditch bottom width ≈ inlet width, use the ditch side slope; if ditch bottom is wider than the inlet, effective side slope is zero, so use a low side slope such as **Sx = 0.01 (1 percent)**. Experience indicates both assumptions are conservative `[HEC22 §7.5.1, pp.123–124]`.
- Small berms placed down-gradient of drop inlets (Figure 7.20) increase interception by impeding bypass; if not overtopped, the berm gives complete interception. Berms are often small (less than 6 in high) and traffic-safe sloped `[p.123]`.
- Berm height for complete interception (continuous grade) or ponding depth (sag) is based on maximum ponding depth from weir flow (Eq. 7.14) or orifice flow (Eq. 7.15) in a sag; see §7.3.1. For a grate in an open channel with a berm the effective weir perimeter is **P = 2(L + W)** (one side not adjacent to a curb; flow captured from both sides) `[p.123]`.
- **RECOMMENDED** freeboard: add freeboard to berm height to avoid overtopping by flow momentum; **0.5 ft** is often a good starting point (varies with situation) `[p.124]`.

### Example 7.11 — Median Ditch Inlet `[HEC22 §7.5.1, pp.124–125]`
**Objective:** intercepted/bypassed flow at a 2 ft × 2 ft (source prints the SI size as "0.61 m by 0.91 m", an apparent inconsistency) P-1-7/8 parallel bar grate in a median ditch; berm height for 100% interception.
Given: B = 2.0 ft (0.61 m); n = 0.03; z = 6; SL = 0.03 ft/ft; Q = 9.9 ft³/s (0.28 m³/s).

| Step | Computation |
|------|-------------|
| 1. Channel parameters (trial d = 0.5 ft; Eqs. 6.7–6.9, 7.24) | A = Bd + zd² = (2.0)(0.5) + (6)(0.5)² = 2.50 ft²; P = B + 2d(z²+1)^0.5 = 8.08 ft; R = A/P = 0.309 ft; Q = (1.49/0.03)(2.50)(0.309)^(2/3)(0.03)^(1/2) = 9.8 ft³/s ≈ 9.9 (OK, d = 0.5 ft) |
| 2. Frontal flow ratio (Eq. 7.25) | Eo = 2.0 / [2.0 + (0.5)(6)] = **0.40** |
| 3. Frontal efficiency | V = Q/A = 9.9/2.50 = 3.96 ft/s; splash-over velocity (Figure 7.8) = 8 ft/s > approach velocity, so Rf = **1.0** (Eq. 7.5) |
| 4. Side flow efficiency (Eq. 7.6) | Sx = 1/z = 1/6 = 0.167; Rs = 1/[1 + (0.15)(3.96)^1.8/((0.167)(2.0)^2.3)] = **0.315**. Eq. 7.6 assumes side flow from one side only (other side at a curb); applying it to two sides is conservative. Note: when the ditch is wider than the inlet, Sx is zero at the inlet edge; a flat slope such as Sx = 0.01 can be used |
| 5. Total efficiency | E = Eo·Rf + Rs·(1 − Eo) = (0.40)(1.0) + (0.315)(1 − 0.40) = **0.59** |
| 6. Interception / bypass | Qi = E·Q = (0.59)(9.9) = **5.8 ft³/s**; Qb = 9.9 − 5.8 = **4.1 ft³/s** |
| 7. Berm height for 100% interception (weir flow, Eq. 7.14) | P = 2(L + W) = 2(2.0 + 2.0) = 8.0 ft; d = [Qi/(Cw·P)]^0.67 = [9.9/((3.0)(8.0))]^0.67 = **0.55 ft** |

- Weir relation as applied: `Qi = Cw · P · d^1.5` with Cw = 3.0 (CU) and Qi set to the full design flow 9.9 ft³/s (see §7.3.1 / ch07c for Eq. 7.14 and Cw). The source writes the substituted numerator as Qi (value 9.9) for 100% interception.
- **Solution:** the P-1-7/8 inlet intercepts about 59% of design flow. For 100% capture, anticipated ponding depth = 0.55 ft (0.17 m); berm height = that depth plus freeboard to prevent momentum overtopping `[p.125]`.

---

## §7.5.2 Embankment Inlets `[HEC22 §7.5.2, p.125]`
- Used where adequate vegetative cover cannot be established on embankment slopes, or where flow down an embankment is concentrated; inlets with downdrains, swales, or chutes protect the embankment.
- Embankment/bridge-adjacent inlets differ from pavement drainage inlets in three ways:
  - Economies of system design (a series of inlets) are often not possible.
  - A closed storm drain system is often unavailable; flow is usually discharged to open chutes or pipe downdrains ending at the toe of the fill slope.
  - Total or near-total interception is sometimes necessary to limit bypass onto a bridge deck.
- Pipe downdrains (Figure 7.21) confine flow and cannot cause erosion along the sides; can be covered to reduce interference with slope maintenance. Open chutes are often damaged by erosion from splash/spill at bends.
- **RECOMMENDED** erosion mitigation at downdrain/chute outlets (high-velocity discharge): extend the discharge point to where erosion is not problematic; provide well-graded gravel or rock; install an elbow or tee at the end of the downdrain; provide other energy dissipators — see HEC-14 (FHWA 2005) for design. No design procedure is given in HEC-22 for downdrains.

---

## Design Procedure (summary)
1. Mark geometric-control inlets (§7.4.1) and low points; add flanking inlets at sags (§7.4.3).
2. Space inlets on continuous grades using the five-step procedure (§7.4.2): trial 300–500 ft, compute Q, T, Qi, Qb; carry Qb to the next inlet.
3. Check maintenance/agency maximum spacing and minimum tc.
4. At sags: size flanking inlets by Eq. 7.22/7.23 (63% depth rule); check 0.3% gradient within 50 ft of the low point.
5. Median/ditch inlets: compute ditch depth (Eq. 7.24), Eo (Eq. 7.25), Rf, Rs, E, Qi, Qb; size berm via weir equation plus about 0.5 ft freeboard.
6. Embankment inlets: downdrain/chute plus outlet energy dissipation (HEC-14).

## Key Points / Notes
- Binding constraint in Example 7.9 is the 360 ft maintenance limit, not spread (T = 5.99 ft vs 6.6 ft allowable). Inlet 40 to 41 = 360 ft; inlet 41 to 42 = 328 ft (Figure 7.18).
- The 63% depth rule (Figure 7.19) gives equal flow split between identical flankers if the primary clogs.
- Constant 74 in Eq. 7.22 is CU only (ft, ft/percent); K in Eq. 7.23 is the same as Eq. 5.1.
- Berm freeboard 0.5 ft is a starting value, not a code minimum.
- Eq. 7.6 for median ditches is conservative (one-sided derivation applied to two sides; flat Sx = 0.01 when bottom wider than inlet).
- Eq. 7.25 uses channel geometry (W / (B + dz)), not the gutter W/T used for curbed pavement.
- Cross-manual: PGCo SWM Ch.8 storm drain inlet spacing follows the same Rational Method inputs; MDOT SHA HDM Ch.5 pavement drainage and inlet-spacing practice; MDOT HDM Ch.3 for Manning's trapezoidal ditch; HEC-14 / MDOT HDM energy dissipators for downdrain outlets (verify HDM chapter numbers against the HDM summary). Median berm backwater as a small retention/quality pocket: verify with DPIE before design (project note, not in HEC-22).

## Cross-References
- Internal HEC-22: §5.1 (Eq. 5.1 K, Eqs. 5.3/5.4 velocity/spread), §6 (Eqs. 6.7–6.9 trapezoidal channels), §7.2 (Eqs. 7.3, 7.5, 7.6, 7.9; Figure 7.8 splash-over velocity), §7.3.1 (Eqs. 7.14, 7.15 sag weir/orifice), Ch.4 (Rational Method, tc).
- Sibling files: `ch07b_inlets_on_grade.md`, `ch07c_inlets_in_sags.md`, `ch05_pavement_drainage.md`.
- SWM Ch.8, MDOT HDM Ch.3/Ch.5, HEC-14 (FHWA 2005), AASHTO 2014/2018.
