# HEC-22 Ch.9 (cont.) — Storm Drain Design Considerations, Preliminary Design, and HGL/EGL Evaluation
**Source:** `docs/manuals/hif24006.pdf`
**Pages:** 157–178 (HEC22 manual pages; PDF pp.189–210; PDF page = manual page + 32)

## Overview
This part of Chapter 9 covers the design criteria that govern storm drain conduits (design and check storm frequency, time of concentration, minimum self-cleaning velocity and grade, cover, alignment, maintenance), the three-step preliminary sizing procedure (Rational Method, full-flow pipes), and the nine-step HGL/EGL evaluation procedure (Steps 4-9) that works upstream from the outfall. Example 9.2 (RCP, n = 0.013, 18-in minimum, 3-ft minimum cover) shows the full procedure. For PGCo design it is the most prescriptive part of HEC-22: it supplies the velocity, cover, and frequency checks and the pass/fail test that the EGL stays below ground. AEP = Annual Exceedance Probability: 0.1 AEP = 10-yr, 0.02 AEP = 50-yr, 0.01 AEP = 100-yr.

---

## 1. Closing of Access Hole Exit Loss (§9.1.6.7 carry-over)

### Equation
```
H_o = K_o · V² / (2g)                                   [HEC22 Eq. 9.31, p.157]
```
- H_o = exit loss, ft (m)
- K_o = exit loss coefficient = **0.4**, dimensionless (Kerenyi et al. 2006) [HEC22 §9.1.6.7, p.157]
- V = velocity in the inflow pipe, ft/s (m/s)
- g = 32.2 ft/s² (9.81 m/s²)

### Notes
- Plunging inflow pipes: take EGL_o as the EGL computed from the inflow pipe hydraulics alone. It does not depend on access hole water depth or losses. [HEC22 §9.1.6.7, p.157]
- At every access hole, repeat the three-part estimate: (1) entrance loss into the outlet pipe, (2) benching, angled inflow, and plunging losses in the access hole, (3) exit loss leaving each inflow pipe. Use the resulting EGL to continue upstream. [HEC22 §9.1.6.7, p.157]
- Example 9.2 applies K_o = 1.0 for the free outfall exit (Step 5, p.171) and K_o = 0.4 for exit from a pipe into an access hole (p.175, p.177). Entrance coefficient K_o = 0.2 is used in the E_aio term (see §6 below).

---

## 2. §9.2 Design Considerations

### 2.1 Design Storm Frequency — §9.2.1 [HEC22 §9.2.1, p.157]
Storm drains are among the most expensive and permanent elements of a drainage system, so the design frequency is chosen for present and future conditions. Frequency selection factors: traffic volume, roadway type/use, speed limit, flood damage potential, and local community needs. Refer to HEC22 §5.1.1 and Table 5.1 for design frequencies (not reproduced here).

| Condition | Frequency | Label | Cite |
|---|---|---|---|
| Major urban highways (state DOT practice) | 0.1 AEP (10-yr) minimum | **TYPICAL** ("Most State highway agencies consider ... as a minimum") | [HEC22 §9.2.1, p.157] |
| Interstate highways, pluvial flooding | no less than 0.02 AEP (50-yr) | **TYPICAL** ("DOTs typically design ... for no less than") | [HEC22 §9.2.1, p.157] |
| Sag point (runoff leaves only via storm drain) | minimum 0.02 AEP (50-yr) | **REQUIRED** ("uses a minimum 0.02 AEP frequency storm") | [HEC22 §9.2.1, p.157] |
| Check storm | 0.01 AEP (100-yr) | **RECOMMENDED** ("typically recommended") | [HEC22 §9.2.1, p.157] |

- **REQUIRED** at sag points: size the sag inlet and the pipe leaving the sag for the 0.02 AEP storm, including bypass from each upstream inlet computed at 0.02 AEP and accumulated at the sag. [HEC22 §9.2.1, p.157]
- **ALLOWABLE** alternative: design the whole upstream system for 0.02 AEP to minimize bypass to the sag. Evaluate each case on its merits (impact and risk of flooding the sag). [HEC22 §9.2.1, p.157]
- **RECOMMENDED**: after initial design, evaluate with the 0.01 AEP check storm to see whether the major drainage system handles the resulting flooding. [HEC22 §9.2.1, p.157]
- **REQUIRED** ("designers establish"): set the **maximum high water** (allowable HGL during the design storm at inlets, access holes, and other ground connections) before the hydraulic evaluation, so the intended function is not impaired and surface flooding is avoided. [HEC22 §9.2.1, p.158]

### 2.2 Time of Concentration and Discharge — §9.2.2 [HEC22 §9.2.2, p.158-159]

**Rules**
- **REQUIRED**: size each inlet and conduit using its own drainage area and time of concentration (Tc). Design flows are **not additive** moving downstream because of timing (flows attenuate). [HEC22 §9.2.2, p.158]
- Inlet Tc = overland travel time to the gutter + gutter travel time to the inlet. [HEC22 §9.2.2, p.158]
- **RECOMMENDED** (common practice): minimum Tc = **5 min** where travel time to the inlet is shorter. [HEC22 §9.2.2, p.158]
- Pipe Tc = (1) time for overland and gutter flow to reach the first inlet + (2) time to flow through the storm drain to the upstream end of the pipe. [HEC22 §9.2.2, p.158]
- The longest Tc normally sets the rainfall intensity for the Rational Method. [HEC22 §9.2.2, p.158]
- Design conditions (callout): design depth, discharge, and pressure flow rarely coexist along the whole system at one instant. [HEC22 §9.2.2, p.158]

**Sub-area check (highly impervious sub-area within a larger area) — two Rational Method calculations; use the larger Q** [HEC22 §9.2.2, p.158-159]
1. Total area, weighted C, intensity at the longest Tc (general case).
2. Intensity at the shorter Tc of the highly impervious sub-area, applied to the sub-area plus the reduced contributing area A_c (Eq. 9.32), with weighted C of the sub-area and A_c.

```
A_c = A · ( t_c1 / t_c2 )                               [HEC22 Eq. 9.32, p.159]
```
- A_c = part of the larger primary area contributing during the shorter Tc, ac (ha)
- A = area of the larger primary area, ac (ha)
- t_c1 = Tc of the smaller, less pervious area, min
- t_c2 = Tc of the larger primary area (as used in the first calculation), min

### 2.3 Minimum Velocity and Grades — §9.2.3 [HEC22 §9.2.3, p.159]
- **TYPICAL / RECOMMENDED**: full-flow velocity **>= 3 ft/s** ("designers typically develop storm drains to maintain full flow pipe velocities of 3 ft/s or greater"); self-cleaning, prevents sediment deposition and loss of capacity. [HEC22 §9.2.3, p.159]
- **RECOMMENDED**: velocity increases slightly with each conduit run and flow stays subcritical; velocity drops in the downstream direction cause sediment and debris settlement in conduits and box appurtenances. [HEC22 §9.2.3 callout, p.159]
- **CAUTION**: high velocities cause impact/abrasion damage from sand, gravel, cobbles, and debris and shorten system life. Savings from sizing conduit down are small relative to total system cost. [HEC22 §9.2.3 callout, p.159]

```
S = K_u · [ n·V / D^0.67 ]²                             [HEC22 Eq. 9.33, p.159]
```
- S = minimum pipe slope, ft/ft (m/m)
- K_u = unit conversion constant = **2.87** (U.S. customary), **6.35** (SI)
- n = Manning's roughness coefficient
- V = target velocity, ft/s (m/s); typically 3 ft/s
- D = pipe diameter, ft (m)

Check: K_u (CU) = 1/K_V² = 1/(0.59)². K_V = 0.59 and K_Q = 0.46 are the constants of Eqs. 9.1/9.2 (see ch09a); K_u = 2.87 is a separate rearranged form, not the same constant.

### 2.4 Cover, Location, and Alignment — §9.2.4 [HEC22 §9.2.4, p.160]
- **TYPICAL / RECOMMENDED minimum cover = 3.0 ft** for highway applications where possible, or follow applicable guidelines ("designers typically maintain minimum cover depth of 3.0 ft where possible"). Minimum cover protects against live and impact loads; maximum cover (fill/dead load) governs at greater heights. [HEC22 §9.2.4, p.160]
- **REQUIRED where criterion not met**: where 3.0 ft cannot be met, evaluate whether the storm drain is structurally capable of supporting the imposed loads. [HEC22 §9.2.4, p.160]
- Load analysis references: AISI 1983 (*Handbook of Steel Drainage and Highway Construction Products*) and ACPA 1978 (*Concrete Pipe Design Manual*); other materials (aluminum, plastics) follow their industry standards. State agencies typically publish height-of-cover tables. [HEC22 §9.2.4, p.160]
- **RECOMMENDED** (callout): consult pavement engineers on pavement structure depth and subgrade compaction before design; where minimum cover allows shallow placement under pavement or compacted zones, consider placing the pipe deeper to avoid damage from pavement installation and future maintenance. [HEC22 §9.2.4 callout, p.160]
- **Location**: typically a short distance behind the curb or in the roadway near the curb; prefer public property (private easements add cost). [HEC22 §9.2.4, p.160]
- **Horizontal alignment**: place storm drains straight between access holes where possible. [HEC22 §9.2.4, p.160]
  - **REQUIRED (should not)**: do not develop curved storm drains in pipe sizes **smaller than 4.0 ft**. [HEC22 §9.2.4, p.160]
  - **ALLOWABLE**: for D >= 4.0 ft, curvature by long-radius bends (preferred) with radius matching standard curves for the pipe material; joint deflection acceptable only for very minor curvature. [HEC22 §9.2.4, p.160]
- **Vertical alignment** governed by outfall elevation, EGL/HGL management, utilities, and obstructions. Gravity-flow utilities (sanitary sewers) are the greatest challenge; then water distribution, gas, electrical/communication lines. Minimize utility adjustments (costly, time-consuming). [HEC22 §9.2.4, p.160]

### 2.5 Maintenance — §9.2.5 [HEC22 §9.2.5, p.160-161]
- Common problems: debris accumulation, sedimentation, erosion, scour, piping, roadway/embankment settlement, conduit structural damage. [HEC22 §9.2.5, p.160-161]
- **RECOMMENDED**: design for the minimum full-flow velocity of §9.2.3 (3 ft/s) to reduce sedimentation (sediment accumulates especially during construction). [HEC22 §9.2.5, p.161]
- **RECOMMENDED**: access hole spacing per Chapter 8 criteria to allow cleaning. [HEC22 §9.2.5, p.161]
- **RECOMMENDED**: riprap aprons or energy dissipators at outlets to limit scour. [HEC22 §9.2.5, p.161]
- Piping/settlement/structural failures usually trace to poor construction; use tight specifications and thorough inspection. [HEC22 §9.2.5, p.161]
- Maintenance program: periodic inspections plus supplemental inspections after storm events. Reference: *Culvert Inspection Manual* (FHWA 1986). [HEC22 §9.2.5, p.161]

---

## 3. §9.3 Preliminary Design [HEC22 §9.3, p.161-162]
Assumes each conduit is initially sized to flow **full under gravity** using the Rational Method; final design checks HGL/EGL per §9.4. Software normally implements the procedure.

**Step 1 — Working plan/profile.** Compile: storm drain locations, flow direction, access holes and other structures, number/label of each structure, locations of all existing utilities (water, sanitary sewer, gas, underground cables). [HEC22 §9.3, p.161]

**Step 2 — Hydrologic parameters for each inlet** (start with the upstream-most run): run length; incremental drainage area to the inlet; runoff coefficient C (composite if needed); inlet Tc. [HEC22 §9.3, p.161-162]

**Step 3 — Size and locate pipes** (starting with the upstream-most pipe). For each pipe compute: [HEC22 §9.3, p.162]
1. Total drainage area = incremental area + all upstream areas draining to the pipe.
2. Cumulative (system) Tc to the upstream end of the pipe: for the upstream-most run equals the inlet Tc; otherwise previous cumulative Tc + upstream pipe travel time.
3. Design Tc = the **larger** of inlet Tc and cumulative Tc.
4. Rainfall intensity from the IDF curve at that Tc.
5. Design discharge Q (Rational Method).
6. Initial pipe slope: approximately the finished roadway slope; modify as needed.
7. Pipe size: use Section 9.1.3 relations (Eqs. 9.1/9.2); flow as close to full as possible (or a desirable d/D), **but not under pressure**. **RECOMMENDED**: 6-in nominal increments; 3-in sizes (e.g., 15, 21 in) usually cost more than the next larger 6-in size. Designer decides between next larger size (part-full flow) or next smaller size (pressure flow).
8. Full-flow capacity (Eq. 9.2).
9. Full and design velocities: V = Q/A if full; from calculations if partial.
10. Conduit travel time = L / V_design.
11. Crown drop: extra drop at the structure beyond the initial pipe slope to offset structure energy losses, using Eq. 9.10 (Approximate Method, §9.1.6.6: H_ah = K_ah V²/2g).
12. Upstream and downstream invert elevations.

Result is a preliminary layout; §9.4 then analyzes HGL and EGL.

### Equations used in preliminary sizing (defined in ch09a; constants as applied in Example 9.2)
```
V_f = (K_V / n) · D^0.67 · S^0.5      K_V = 0.59 (CU)   [HEC22 Eq. 9.1, applied p.169]
Q_f = (K_Q / n) · D^2.67 · S^0.5      K_Q = 0.46 (CU)   [HEC22 Eq. 9.2, applied p.166, p.169]
D   = [ Q·n / (K_Q · S^0.5) ]^0.375   (Eq. 9.2 solved for D)  [applied p.166]
S_f = [ Q·n / (K_Q · D^2.67) ]²       [HEC22 Eq. 9.4, applied p.171]
H_f = S_f · L                         [HEC22 Eq. 9.3, applied p.171]
H_ah = K_ah · V² / (2g)               [HEC22 Eq. 9.10, applied p.170]
```
- Q = discharge, ft³/s; D = diameter, ft; S = slope, ft/ft; n = Manning's n; V = velocity, ft/s; L = pipe length, ft; K_ah = access hole loss coefficient (Table 9.4; e.g., 0.5 inlet-straight run, 1.5 inlet-90 deg angle as used in Example 9.2).
- Partial-flow velocity approximation used in the example (software uses Manning for a partially full circular section): V = **0.75 V_f** if Q <= 0.5 Q_f; V = **1.1 V_f** if Q > 0.5 Q_f. [HEC22 Ex. 9.2, p.169]
- Invert rule (callout): pipe invert **no higher than** ground elevation - minimum cover - pipe diameter (wall thickness assumed included in minimum cover; add explicitly where the jurisdiction does not). [HEC22 Ex. 9.2 callout, p.169]

---

## 4. §9.4 Hydraulic and Energy Grade Line Evaluation [HEC22 §9.4, p.163-165]
Energy loss method; computation **starts at the outfall and proceeds upstream** (opposite to the downstream-direction pipe sizing of §9.3). Most systems are designed for subcritical flow, where pipe and access hole losses are summed upstream. **If supercritical flow occurs, pipe and access hole losses are NOT carried upstream**; advance to the next upstream pipe and continue until the system returns to subcritical. Figure 9.9 (p.163) illustrates EGL/HGL with losses at the outlet and at each access hole and can serve as a spreadsheet template. [HEC22 §9.4, p.163]

### Step 4 — Tailwater at the outfall [HEC22 §9.4, p.163-164]
- Estimate the water surface at the discharge point (pond, lake, tidal receiving water, stream, or critical depth in the discharge pipe if receiving elevation is below the pipe invert). Large receiving bodies are assumed to have no velocity (EGL_TW = HGL_TW). Analysis may involve coincident flow, tidal assumptions, or detention routing. Coincident flows: HEC-19 (FHWA 2022b).
- Compute critical depth in the conduit for the design discharge. If receiving water is **below** critical depth elevation at the outfall, critical depth controls; if above, the receiving water influences the energy state.
- Tailwater rule, from §9.1.5, p.143 (not restated on pp.163-164): "If the tailwater elevation is below the invert elevation of the outlet conduit, the tailwater has no influence on the HGL. If above the invert elevation but below critical depth in the outfall pipe, the tailwater also has no influence on the HGL." **RECOMMENDED**: "In most cases, designers use the greater of the design tailwater elevation or the average of critical depth and the height of the storm drain conduit, (y_c + D)/2, as the starting point for HGL evaluation." [HEC22 §9.1.5, p.143]
- From the initial elevation, flow area, and discharge, compute total energy at the outfall (HGL = initial elevation; EGL = HGL + velocity head).

### Step 5 — HGL/EGL at the downstream end of the next pipe (just inside the pipe) [HEC22 §9.4, p.164]
For each pipe use the downstream structure's energy state as tailwater (for the outfall pipe, the tailwater elevation is substituted for EGL_a). Cases A and E apply to steep pipes as well; all five cases apply to mildly sloped pipes.

**Table 9.6. Case conditions and downstream EGL estimates [HEC22 Table 9.6, p.164]**

| Case | Situation | EGL_o Estimate |
|---|---|---|
| A | EGL_a >= TOC_o (submerged) | EGL_a + exit loss |
| B | TOC_o >= EGL_a > BOC_o + y_n | BOC_o + velocity head + exit loss |
| C | BOC_o + y_n >= EGL_a > BOC_o + y_c | BOC_o + max(EGL_a + exit loss or normal depth + velocity head) |
| D | BOC_o + y_c >= EGL_a > BOC_o | BOC_o + normal depth + velocity head |
| E | BOC_o >= EGL_a (plunging pipe) | BOC_o + normal depth + velocity head |

- EGL_a = EGL in the downstream access hole (or tailwater EGL for the outfall pipe)
- TOC_o = top of crown (inside top) of the outflow pipe = BOC_o + D
- BOC_o = bottom (invert) of the outflow pipe at the downstream end
- y_n = normal depth; y_c = critical depth
- Case C: take the **larger** (conservative) of the two EGL_o estimates.
- Case B: velocity head is at the partial-flow velocity over the downstream-face flow area, not the full-flow velocity (Example 9.2 uses A_f/A from face depth d_f/D, p.177).

### Step 6 — HGL/EGL at the upstream end of the pipe [HEC22 §9.4, p.164]
HGL_i = depth of flow in conduit + invert elevation (slope times length change). Use Table 9.7 to classify. Conditions A, B, C: EGL_i = EGL_o + pipe friction loss (Eqs. 9.3/9.4) + minor pipe losses (bend, transition, etc.), HGL_i = EGL_i - V²/2g. Condition D: compute velocity head at normal depth; HGL_i = BOC_i + y_n; EGL_i = HGL_i + V²/2g; downstream losses not carried upstream.

**Table 9.7. Flow conditions at the upstream end of a conduit [HEC22 Table 9.7, p.164]**

| Condition | Situation | Flow Condition |
|---|---|---|
| A | HGL_i >= TOC_i | Full flow (surcharge) |
| B | TOC_i >= HGL_i > BOC_i + y_n **and** TOC_i >= HGL_i > BOC_i + y_c | Conduit not full but conditions are downstream-controlled |
| C | BOC_i + y_n >= HGL_i > BOC_i + y_c | Subcritical partial flow conditions |
| D | BOC_i + y_c >= HGL_i | Supercritical partial flow conditions |

- HGL_i = HGL at upstream end; TOC_i, BOC_i = top and bottom of crown (invert) at the upstream end.

### Step 7 — EGL/HGL in a structure [HEC22 §9.4, p.165]
- Use §9.1.6 methods; **preferred: FHWA access hole method §9.1.6.7** (Eqs. 9.11-9.29). HGL at the structure = HGL at the upstream end of the outflow conduit plus structure losses, calculated for the outflow discharge. Consider every lateral/trunk line entering (each handled via §9.1.6.7; exit loss Eq. 9.31 for each inflow pipe).
- E_ai = max(E_aio, E_ais, E_aiu); then E_a = E_ai + H_a with H_a from benching, angled inflow, and plunging terms (Eq. 9.27); EGL_a = E_a + Z_a (Eq. 9.29).
- If the downstream condition is supercritical (Condition D in Step 6), E_aio = 0; E_ais and E_aiu (inlet control, Eqs. 9.17/9.18) govern. [HEC22 Ex. 9.2, p.175, p.177]

### Step 8 — Repeat Steps 5-7 upstream [HEC22 §9.4, p.165]
Continue until terminal structures (no additional computation needed at a terminal inlet beyond its own structure EGL); handle remaining branches in turn.
- **RECOMMENDED**: avoid conduit runs with supercritical flow. Hydraulic jumps inside conduits are hard to predict and can cause "blowouts" or structure damage. Hydraulic drops at junctions are preferable; they do not shorten travel time or raise intensity as high conduit velocities do. [HEC22 §9.4 Step 8, p.165]

### Step 9 — Examine the results [HEC22 §9.4, p.165]
- **REQUIRED check**: ground surface elevation **above** the EGL at every structure (the HGL/EGL must be below ground). [HEC22 §9.4, p.165]
- **REQUIRED check**: exterior top of conduit below the pavement structure, adjacent roadside features, and other appurtenances. [HEC22 §9.4, p.165]
- If improvement is possible (diameters, inverts, etc.), revise and repeat. Iterative spreadsheet solvers and macros reduce effort (callout). [HEC22 §9.4, p.165]

---

## 5. Example 9.2 — Storm Drain Design (compact worked procedure) [HEC22 Ex. 9.2, p.165-177]

**Objective:** pipe sizes and inverts, then HGL evaluation. **Given:** RCP, n = 0.013; **minimum pipe diameter 18 in (460 mm) for maintenance**; **minimum cover 3 ft (0.91 m)**; 100 percent capture by inlets; 4-lane roadway, roadway slope about 3% (Figure 9.10, p.167: 40 at STA 20+00, 41 at 16+40, 42 at 13+12 with access hole 43 and outlet 44 to Ditch B). [HEC22 Ex. 9.2, p.165-167]

**Table 9.8. Intensity-duration data for example [HEC22 Table 9.8, p.166]**

| Time (min) | 5 | 10 | 15 | 20 | 30 | 40 | 50 | 60 | 120 |
|---|---|---|---|---|---|---|---|---|---|
| Intensity (in/h) | 7.1 | 5.9 | 5.1 | 4.5 | 3.5 | 3.0 | 2.6 | 2.4 | 1.4 |

**Table 9.9. Drainage area information for example [HEC22 Table 9.9, p.166]**

| Structure Number | Structure Type | Drainage Area (ac) | Runoff Coefficient | Time of Concentration (min) |
|---|---|---|---|---|
| 40 | Inlet | 0.64 | 0.73 | 3 |
| 41 | Inlet | 0.35 | 0.73 | 2 |
| 42 | Inlet | 0.32 | 0.73 | 2 |
| 43 | Access hole | n/a | n/a | n/a |
| 44 | Outlet | n/a | n/a | n/a |

Figure 9.10 (plan and typical section) p.167; Figure 9.11 (profiles: ground and inverts) p.168.

### 5.1 Preliminary sizing (Steps 1-3) [p.166, p.169-171]

| Pipe | A (ac) | Design Tc | Q (ft³/s) | D | Slope | L (ft) | V (ft/s) | Crown drop | Invert up / down (ft) |
|---|---|---|---|---|---|---|---|---|---|
| 40-41 | 0.64 | 5 min (min) | 3.3 | 18 in (calc. 9.6 in; min 18 in governs) | 3% | 361 | 7.73 (0.75 V_f; V_f = 10.3, Q_f = 18.1) | 0 (upstream-most) | 365.50 / 354.67 |
| 41-42 | 0.99 | 5 min (sys. 3+1 = 4 min) | 5.1 | 18 in | 3% | 328 | 8.7 | 0.6 ft (K_ah = 0.5) | 354.07 / 344.23 |
| 42-43 | 1.31 | 5 min | 6.75 | 24 in (calc. 1.96 ft) | 0.1% | 14.1 | 2.6 | 0.16 ft (K_ah = 1.5, 90 deg) | 344.07 / 344.06 |
| 43-44 | 1.31 (no added area) | no addition | 6.75 | 24 in (calc. 1.27 ft; not reduced, to prevent clogging) | 1% | 55.8 | 6.1 | 0.87 ft required; actual drop 12.79 ft | 331.27 / 330.71 (outfall) |

- Q = CiA with C = 0.73, i = 7.1 in/h at the 5-min minimum Tc. Travel times rounded up to 1 min or down to 0 min as stated in the source (0.8, 0.6 min -> 1 min; 0.09, 0.15 min -> 0 min). [p.166, p.169-170]
- Upstream invert 40: Z_u/s = ground - cover - D = 370.0 - 3.0 - 1.5 = 365.5 ft. Cover check at 41 end: 354.67 + 3.0 + 1.5 = 359.17 ft < ground 360.0 ft, OK. [p.169]
- Downstream-most pipe: downstream invert set to the outfall elevation 330.71 ft; upstream invert = 330.71 + 0.01(55.8) = 331.27 ft. [p.171]

### 5.2 HGL/EGL evaluation (Steps 4-8) [p.171-177]
**Step 4 (tailwater):** pool elevation HGL_TW = EGL_TW = 333.5 ft (no pool velocity head). [p.171]

**Pipe 43-44 (outfall), full iteration traced:**
- **Step 5:** BOC_o = 330.71 ft, TOC_o = 332.71 ft; 333.5 > 332.71, so **Case A** (submerged). V = Q/A = 6.75/3.14 = 2.15 ft/s, V²/2g = 0.07 ft. Exit loss H_o = (1.0)(0.07) = 0.07 ft. EGL_o = 333.5 + 0.07 = 333.57 ft; HGL_o = 333.57 - 0.07 = 335.50 ft as printed in the source (the arithmetic gives 333.50 ft; source typo).
- **Step 6:** L = 55.8 ft, BOC_i = 331.27 ft, TOC_i = 333.27 ft. S_f = [(6.75)(0.013)/((0.46)(2.0)^2.67)]² = 0.00090 ft/ft; H_f = 0.05 ft; no bend/contraction/expansion/junction losses. EGL_i = 333.57 + 0.05 = 333.62 ft; HGL_i = 333.62 - 0.07 = 333.55 ft; E_i = EGL_i - BOC_i = 2.35 ft. HGL_i (333.55) > TOC_i (333.27): **Condition A** (surcharge), losses carried upstream.
- **Step 7 (structure 43):** E_ai = max(E_aio, E_ais, E_aiu):
  - E_aio = E_i + H_i, with H_i = K_o V_o²/2g = (0.2)(0.07) = 0.014 ft: E_aio = 2.364 ft
  - Discharge intensity DI = Q / [A (D g)^0.5] = 6.75 / [(pi/4)(2.0)² (2.0 x 32.2)^0.5] = 0.268
  - E_ais = 1.0 DI² D = 0.14 ft (Eq. 9.17)
  - E_aiu = 1.6 DI^0.67 D = 1.32 ft (Eq. 9.18)
  - E_ai = 2.36 ft (max)
  - C_B = -0.05 (E_ai/D < 1: flat bench, unsubmerged access hole); C_theta = 0.0 (plunging flow, theta_w = 180 deg despite a 45 deg bend)
  - Plunging: z_k = 334.06 - 331.27 = 12.79 ft; h_k = (z_k - E_ai)/D_o = (12.79 - 2.29)/2.0 = 5.25; C_P = Sum(Q_k h_k)/Q_o = 5.25 (one inflow)
  - Net-energy check E_ai > E_i: 2.36 > 2.35, OK. H_a = (E_ai - E_i)(C_B + C_theta + C_P) = (2.36 - 2.35)(-0.05 + 0.0 + 5.25) = 0.05 ft
  - E_a = 2.36 + 0.05 = 2.41 ft; EGL_a = E_a + BOC_i = 2.41 + 331.27 = 333.68 ft < ground 347.76 ft, OK.

**Pipe 42-43 (Case E, plunging):** EGL_a (333.68) < BOC_o (344.06) so plunging (the source text on p.173 words this test as "not plunging (case E)"; it is Case E). Part-full: Q/Q_f = 6.75/7.12 = 0.95, y_n = 1.56 ft, V = 2.6 ft/s, V²/2g = 0.10 ft, y_c = 0.80 ft, H_o = 0. EGL_o = BOC_o + y_n + V²/2g = 344.06 + 1.56 + 0.10 = 345.72 ft. Upstream: S_f taken as actual pipe slope (344.07 - 344.06)/14.1 = 0.0007 ft/ft (the downstream invert was dropped 2-3 in, changing the original slope), H_f = 0.01 ft, EGL_i = 345.73 ft, HGL_i = 345.63 ft; y_n and y_c comparison gives **Condition C** (subcritical partial flow); losses carried upstream (the source text on p.173 first states "condition A" in error). Structure 42: E_ai = 1.68 ft (E_aio governs); C_B = -0.05; C_theta = 4.5(Sum Q_j/Q_o) cos(theta_w/2) = 4.5(5.1/6.75)cos(90/2) = 2.40; plunging z_k = 349.31 - 344.07 = 5.24, h_k = 1.78, C_P = 0.44; E_ai > E_i (1.68 > 1.66), H_a = 0.06 ft; E_a = 1.74 ft; EGL_a = 345.81 ft < surface 349.31 ft, OK. [p.172-174]

**Pipe 41-42 (supercritical, Condition D):** Step 5: EGL_a (345.81) > TOC_o (345.73), **Case A**; V = 2.9 ft/s, V²/2g = 0.13 ft, H_o = (0.4)(0.13) = 0.05 ft, EGL_o = 345.86 ft. Step 6: S_f = 0.0024, H_f = 0.78 ft, EGL_i = 346.64 ft, HGL_i = 346.51 ft first computed, but with Q/Q_f = 0.28, V = 8.86 ft/s, y_n = 0.56 ft and y_c = 0.87 ft, BOC_i + y_c (354.94) >= HGL_i: **Condition D**. Losses are not carried upstream: HGL_i = y_n + BOC_i = 354.63 ft; EGL_i = 354.63 + 1.22 = 355.85 ft. A hydraulic jump would likely occur in the barrel because the downstream portion is nearly submerged by the access hole; energy should not decrease moving upstream, and assuming full flow could give erroneous results. [p.174-175]

**Structure 41:** E_aio = 0 (Condition D upstream of the structure's outflow pipe, per source); DI = 0.415, E_ais = 0.26 ft, E_aiu = 1.33 ft, E_ai = 1.33 ft; C_B = -0.05, C_theta = 0.0 (theta_w = 180 deg); C_P = 1.08. E_ai (1.33) < E_i (1.78), so **use E_i as the net energy**: E_a = 1.78 ft, EGL_a = 1.78 + 354.07 = 355.85 ft < surface 360.0 ft, OK. [p.175-176]

**Pipe 40-41 and structure 40:** Step 5: EGL_a (355.85) between TOC_o (356.17) and BOC_o + y_n (355.34): **Case B**. d_f = 355.85 - 354.67 = 1.18 ft, d_f/D = 0.79, A_f/A = 0.84, A_f = 1.49 ft² (source prints 1.77 for A, then A_f = 1.49), V_f = 2.21 ft/s, V_f²/2g = 0.08 ft, H_o = 0.4(0.08) = 0.03 ft; EGL_o = 355.88 ft, HGL_o = 355.80 ft. Step 6: BOC_i = 365.50 ft, TOC_i = 367.00 ft; y_n = 0.45 ft < y_c = 0.67 ft, **Condition D** (supercritical partial flow); losses not carried upstream: HGL_i = y_n + BOC_i = 365.95 ft, EGL_i = HGL_i + V²/2g = 365.95 + 0.90 = 366.85 ft (jump likely in barrel). Structure 40 (terminal inlet, no inflow pipe, p.177-178): E_aio = 0 (Condition D), DI = 3.3/[(π/4)(1.5)²(1.5·32.2)^0.5] = 0.269, E_ais = 1.0·DI²·D = 0.11 ft, E_aiu = 1.6·DI^0.67·D = 1.00 ft, E_ai = 1.00 ft; C_B = 0.0 (no inflow pipes, benching not a factor); C_θ = 0.0 (no inflow pipes, angled inflow not a factor); plunging from inlet: z_k = 370.0 - 365.50 = 4.50 ft, h_k = (z_k - E_ai)/D_o = (4.50 - 1.00)/1.5 = 2.34 ft, C_P = ((ΣQ_k)(h_k))/Q_o = (3.3)(2.34)/3.3 = 2.34. Net energy check: E_ai (1.00) > E_i (1.35)? NOT true, so **use E_i as net energy**: E_a = E_i = 1.35 ft; EGL_a = E_a + BOC_i = 1.35 + 365.50 = 366.85 ft. Surface elev 370.0 > 366.85, OK. Step 9: all EGLs below ground, cover satisfied. [p.176-178]

### Outcome
All structures show the EGL below ground (e.g., 333.68 < 347.76 at 43; 345.81 < 349.31 at 42; 355.85 < 360.0 at 41; 366.85 < 370.0 at 40). The example demonstrates submerged Case A, plunging Case E, Case B, subcritical Condition C, supercritical Condition D (losses dropped), E_aio = 0 at structures downstream of supercritical pipes, and the E_a = E_i floor at a terminal inlet where computed E_ai falls below E_i.

---

## Cross-Manual Notes
- **PGCo SWM §8.3.3-8.3.4** — PGCo storm drain design criteria (design frequency, minimum velocity, minimum cover). HEC-22 gives 3 ft/s minimum full-flow velocity, 3.0 ft cover, 10-yr minimum on major urban highways with 50-yr at sags and interstates, and a 100-yr check; **verify PGCo values (cover and frequency in particular) before applying and flag any difference**. Not verified here.
- **MDOT HDM Ch.5** — SHA storm drain frequency by road classification and HGL procedure; may differ from HEC-22 §9.2.1 and the FHWA access hole method.
- Rational Method: PGCo SWM §8.2.1; HDM §2.7; HEC22 §4.2.2.
- HEC-19 (FHWA 2022b) for coincident flows at the outfall; HEC-14 for outfall energy dissipators if scour is expected.
- Partial-flow depth/velocity ratios (y_n, Q/Q_f vs V/V_f) come from partial-flow charts or software; not reproduced here.

## Key Points / Notes
- **Three Manning-based constants**: K_V = 0.59 (velocity, Eq. 9.1), K_Q = 0.46 (discharge, Eq. 9.2), K_u = 2.87 (Eq. 9.33 minimum slope); SI values for K_u = 6.35. Do not interchange.
- Sag point rule is dual: size sag inlet and pipe for 0.02 AEP, **or** design the upstream system for 0.02 AEP to limit bypass. Both are acceptable.
- The Eq. 9.32 sub-area check is commonly overlooked; the shorter Tc of an impervious sub-area can govern.
- The Approximate Method crown drop (Eq. 9.10) in Step 3 is only a pre-sizing offset; the final HGL check uses the FHWA method and may require changes (the example found a 12.79-ft actual drop vs 0.87 ft required at structure 43).
- EGL computation runs outfall to upstream; pipe sizing runs upstream to downstream.
- Supercritical reaches: do not propagate losses upstream; set E_aio = 0 at the upstream structure; avoid designing supercritical runs where possible.
- Min diameter 18 in in the example is a maintenance-based assumption; do not reduce a downstream conduit below the upstream size even if hydraulics allow (clogging) [HEC22 Ex. 9.2, p.170].
- Source typos noted in Example 9.2: HGL_o at outfall printed as 335.50 ft (arithmetic gives 333.50 ft), "condition A" text at pipe 42-43 Step 6 (analysis gives Condition C), H_k 3.06 vs 3.08 at structure 41. These do not change the conclusions.
