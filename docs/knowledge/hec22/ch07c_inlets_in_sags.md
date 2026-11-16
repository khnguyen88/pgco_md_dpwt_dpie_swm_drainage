# HEC22 Ch.7c — Interception Capacity of Inlets in Sag Locations
**Source:** `docs/manuals/hif24006.pdf`
**Pages:** 105–114 (manual) · PDF pp. 137–146
**Section range:** §7.3 – §7.3.4

## Overview
Section 7.3 gives the interception capacity of grate, curb-opening, slotted, and combination inlets located at sag (sump) points, where all approaching runoff must pass through the inlet. Each inlet type is analysed with a weir equation (shallow ponding) and an orifice equation (deeper ponding), with a transition zone between them. Because clogging at a sag creates hazardous ponding, the manual prefers combination or curb-opening inlets over grate-only inlets. This section follows §7.2 (inlets on grade, `ch07b_inlets_on_grade.md`) and precedes §7.4 inlet location and median/embankment inlets (`ch07d_inlet_location_median.md`). Inlet clogging factors are in §7.1.3 `[HEC22 §7.3, p.105]`.

## General Sag Behavior (§7.3)
- Inlets in sags operate as **weirs** at low depth and as **orifices** at greater depth; orifice onset depends on grate size, curb-opening height, or slot width `[HEC22 §7.3, p.105]`.
- Between the weir and orifice depths is a **transition stage** where control fluctuates between weir and orifice `[HEC22 §7.3, p.105]`.
- **REQUIRED (design practice):** in the transition stage, evaluate both weir and orifice control and design using the **more conservative** result `[HEC22 §7.3, p.105]`.
  - Computing interception for a given depth: use the equation giving the **lowest** capacity `[HEC22 §7.3.3, p.113]`.
  - Computing ponding depth for a given flow: use both equations and take the **highest** depth `[HEC22 §7.3.1, p.107]`, `[HEC22 §7.3.3, p.113]`.
- Passing debris is critical at sags: total or partial clogging can cause hazardous ponded conditions `[HEC22 §7.3, p.105]`.
- **RECOMMENDED:** use combination inlets or curb-opening inlets rather than grate inlets alone in sags `[HEC22 §7.3, p.105]`.
- Figures 7.13 and 7.14 (on-grade performance comparison) neglect debris and clogging `[HEC22 §7.3, p.105]`.

## §7.3.1 Grate Inlets in Sags
- A grate in a sag acts as a **weir** (over the perimeter) at shallow depth and as an **orifice** (over clear opening area) at greater depth. Larger grates remain weir-controlled to greater depths than smaller grates `[HEC22 §7.3.1, p.106]`.

### Equation 7.14 — Grate weir flow
```
Qi = Cw · sqrt(2g) · P · d^1.5
```
- Qi = intercepted flow, ft³/s (m³/s)
- Cw = weir coefficient, typically **0.37**
- P = perimeter of grate **disregarding the side against the curb**, ft (m). For a grate at a curb: **P = L + 2W** (L = grate length, W = grate width) `[HEC22 §7.3.1, p.106]`
- d = **average depth across the grate**, ft (m); d = (d1 + d2)/2 (Figure 7.15; d2 = depth at curb, d1 = depth at far edge of grate)
- g = 32.2 ft/s² (9.81 m/s²)
- Equation is dimensionally consistent in either unit system with the g shown (no separate Ku constant given) `[HEC22 §7.3.1, p.106]`.

### Equation 7.15 — Grate orifice flow
```
Qi = Co · Ag · (2g·d)^0.5
```
- Qi = intercepted flow, ft³/s (m³/s)
- Co = orifice coefficient, usually **0.67**
- Ag = clear opening area of grate, ft² (m²) = L × W × opening ratio
- d = average depth across the grate, ft (m)
- g = 32.2 ft/s² (9.81 m/s²) `[HEC22 §7.3.1, p.106]`

### Figure 7.15 — Grate definition sketch (reference)
Profile view: d2 at curb, d1 at grate edge away from curb, d = (d1 + d2)/2. Plan view: W = grate width (perpendicular to curb), L = grate length (along curb) `[HEC22 §7.3.1, p.106]`.

### Grate opening ratio
- Clear opening area = total area (L × W) × opening ratio `[HEC22 §7.3.1, p.107]`.
- Burgi (1978b) FHWA tests on three grate styles: for flat-bar grates (P-1-7/8-4, P-1-1/8) the clear opening = total area less area of longitudinal and lateral bars `[HEC22 §7.3.1, p.107]`.
- Curved vane grate: projected bar area is 68% of the grate area (net opening 32%), but it performed like a grate with a **35%** net opening (about 10% better) `[HEC22 §7.3.1, p.107]`.
- Tilt-bar grates were not tested; extrapolation gives **34%** net opening for 30-degree tilt-bar and **zero** for 45-degree tilt-bar. The 45-degree tilt-bar still has greater than zero capacity `[HEC22 §7.3.1, p.107]`.
- Tilt-bar and curved vane grates enhance interception on grade, but because of the low opening ratio they **perform poorly in sumps under orifice flow** `[HEC22 §7.3.1, p.107]`.

### Table 7.5 — Grate opening ratios
| Grate | Opening Ratio |
|-------|---------------|
| P-1-7/8-4 * | 0.8 |
| P-1-7/8 | 0.9 |
| P-1-1/8 * | 0.6 |
| Reticuline | 0.8 |
| Curved vane * | 0.35 |
| 30° tilt-bar | 0.34 |

*Laboratory tested. `[HEC22 §7.3.1, p.107]`

### Clogging of grates in sags
- Weir flow: model clogging as a **reduction of perimeter**; orifice flow: model as a **reduction of opening area** `[HEC22 §7.3.1, p.107]`.
- **RECOMMENDED:** recognize that a clogging scenario may affect effective opening area and effective perimeter to different degrees. Example: leaves at the curb may block 25% of the opening area but a smaller percentage of perimeter, since only the curb-side perimeter is affected `[HEC22 §7.3.1, p.107]`.
- Example 7.5 applies the same 50% factor to both for simplicity (see Key Points).

### Example 7.5 — Grate inlet in a sag (pp.107–108)
**Objective:** find grate size required to maintain allowable spread.
Given: Sx = 0.05 ft/ft; SW = 0.05 ft/ft; n = 0.016; Q = 6.71 ft³/s (0.19 m³/s); T = 9.84 ft (3.0 m) allowable; grate P-1-7/8-4, W = 2.0 ft (0.61 m); clogging = 50% from the curb (assumed) `[HEC22 §7.3.1, p.107–108]`.

| Step | Computation | Result |
|------|-------------|--------|
| 1. Required perimeter, no clogging (weir) | d2 = T·Sx = 9.84(0.05) = 0.49 ft; d = d2 − (W/2)·SW = 0.49 − (2.0/2)(0.05) = 0.44 ft; P = Qi/[Cw(2g)^0.5 d^1.5] = 6.71/[(0.37)(64.4)^0.5(0.44)^1.5] | P = 7.66 ft |
| 2. Required perimeter, 50% clogged (weir) | Peff = 7.66 = L + 0.5(2W) = L + 0.5(2)(2.0) → L = 5.66 ft; select double 2 ft × 3 ft grate; Peff = 0.5(2)(2.0) + 6 | Peff = 8 ft |
| 3. Check depth, weir | d = [Q/(Cw(2g)^0.5 P)]^0.67 = [6.71/((0.37)(64.4)^0.5(8.0))]^0.67 | d = 0.43 ft (meets spread with clogging) |
| 4. Required opening area, no clogging (orifice) | Ag = Qi/[Co(2gd)^0.5] = 6.71/[(0.67)(2(32.2)(0.44))^0.5] | Ag = 2.15 ft² |
| 5. Required opening area, 50% clogged (orifice) | Ag,eff = 2.15 = L(2.0)(0.8)(0.5) → L = 2.67 ft; select single 2 ft × 3 ft grate; Ag,eff = (0.5)(2.0)(3.0) | Ag,eff = 3 ft² |
| 6. Check depth, orifice | d = [Qi/(Co·Ag)]²/(2g) = [6.71/((0.67)(3.0))]²/(2(32.16)) | d = 0.17 ft < 0.43 ft, so weir equation controls; orifice disregarded |

**Solution:** a double 2 ft × 3 ft (0.61 m × 0.91 m) grate 50% clogged from the curb is adequate. Because grates tend to clog completely, **RECOMMENDED** to consider a combination or curb-opening inlet in a sag where ponding can occur, and flanking inlets in long flat vertical curves `[HEC22 §7.3.1, p.109]`.

## §7.3.2 Curb-Opening Inlets in Sags
- Weir flow up to a ponding depth equal to the opening height h (non-depressed inlet) `[HEC22 §7.3.2, p.109]`.
- Orifice flow at depths above approximately **1.4 × h**; transition zone between h and ~1.4h `[HEC22 §7.3.2, pp.109–110]`.
- Capacity depends on curb-opening height and length and on water depth at the curb. Effective depth at the curb may be increased (reducing spread) by a continuously depressed gutter, a locally depressed curb opening, or increased cross slope `[HEC22 §7.3.2, p.109]`.
- Non-depressed inlet with uniform gutter: weir location is at the lip of the curb opening, weir length equals inlet length (Figure 7.16). Depressed inlet: weir location is at the edge of the gutter depression; effective weir length depends on depression width and curb-opening length `[HEC22 §7.3.2, p.109]`.

### Equation 7.16 — Undepressed curb opening, weir flow
```
Qi = Cw · sqrt(2g) · L · d^1.5
```
- Qi = intercepted flow, ft³/s (m³/s)
- Cw = weir coefficient, typically **0.37**
- L = length of curb opening, ft (m)
- d = depth at curb, ft (m); valid for d ≤ h (opening height)
- g = 32.2 ft/s² (9.81 m/s²) `[HEC22 §7.3.2, p.109]`

### Equation 7.17 — Locally depressed curb opening, weir flow
```
Qi = Cw · sqrt(2g) · (L + 1.8W) · d^1.5
```
- Cw = weir coefficient, typically **0.29** (less than Eq. 7.16 because test depths were not measured at the weir and drawdown occurs between measurement point and weir)
- L = length of curb opening, ft (m)
- W = lateral width of depression, ft (m)
- d = depth at the curb **measured from the pavement cross-slope (Sx)**, ft (m)
- g = 32.2 ft/s² (9.81 m/s²) `[HEC22 §7.3.2, pp.109–110]`

### Equation 7.18 — Weir-flow depth limit for depressed inlet
```
di <= h = d + a
```
- di = depth at curb with local depression, ft (m)
- h = curb-opening height, ft (m)
- d = depth at curb measured from the pavement cross-slope (Sx), ft (m)
- a = depth of depression, ft (m)
- **REQUIRED condition** for Eq. 7.17 to be valid: depth at curb must be less than the curb-opening height `[HEC22 §7.3.2, p.110]`.

### Equation 7.19 — Curb opening, orifice flow (depressed or undepressed)
```
Qi = Co · Ao · (2g·do)^0.5
```
- Qi = intercepted flow, ft³/s (m³/s)
- Co = orifice coefficient, usually **0.67**
- Ao = clear area of opening, ft² (m²) = **curb-opening length × opening height (L × h)** (not L × W)
- do = effective head on the center of the orifice throat, ft (m)
- g = 32.2 ft/s² (9.81 m/s²)
- Applies to other configurations when effective head and clear opening area are appropriately selected `[HEC22 §7.3.2, p.110]`.

### Figure 7.17 — Effective head (do) by throat configuration
| Throat | do |
|--------|----|
| (a) Horizontal | do = di − h/2 |
| (b) Inclined (θ from horizontal) | do = di − (h/2)·sin θ |
| (c) Vertical | do = di |

`[HEC22 §7.3.2, p.111]`. A limited throat width can cause orifice flow at depths less than the opening height, reducing capacity `[HEC22 §7.3.2, p.110]`.

### Applicability limits and notes
- **RECOMMENDED:** for curb openings longer than **12 ft**, Eq. 7.16 (non-depressed) gives flows exceeding Eq. 7.17; since depressed inlets perform at least as well as non-depressed inlets of the same length, Eq. 7.16 is most accurate for **all curb-opening inlets longer than 12 ft** `[HEC22 §7.3.2, p.110]`.
- Continuously depressed gutters were not lab tested for FHWA; Eq. 7.17 is expected to give **conservative** estimates for them `[HEC22 §7.3.2, p.110]`.

### Figure 7.16 — Curb-opening definition sketch (reference)
Defines h (opening height), d (depth at curb), a (depression depth), W (depression width), L (opening length) `[HEC22 §7.3.2, p.109]`.

### Example 7.6 — Curb inlet in a sag (pp.111–112)
**Objective:** interception without and with local depression.
Given: Sx = 0.02 ft/ft; L = 8.2 ft (2.5 m); h = 0.43 ft (0.13 m); T = 8.2 ft (2.5 m); depression a = 1 in (25.4 mm), W = 2 ft (0.61 m) `[HEC22 §7.3.2, pp.111–112]`.

| Step | Computation | Result |
|------|-------------|--------|
| 1. Depth, undepressed | d = T·Sx = 8.2(0.02) | 0.16 ft < h = 0.43 ft, weir controls |
| 2. Qi, undepressed (Eq. 7.16) | (0.37)(64.4)^0.5(8.2)(0.16)^1.5 | **1.6 ft³/s** |
| 3. Depth, depressed | di = d + a = Sx·T + a = (0.02)(8.2) + 1/12 | 0.25 ft < h = 0.43 ft, weir controls |
| 4. Qi, depressed (Eq. 7.17) | P = L + 1.8W = 8.2 + 1.8(2.0) = 11.8 ft; Qi = (0.29)(64.4)^0.5(11.8)(0.16)^1.5 | **1.7 ft³/s** |

**Solution:** undepressed 1.6 ft³/s (0.045 m³/s); depressed 1.7 ft³/s (0.048 m³/s); local depression increased interception by about 7 percent `[HEC22 §7.3.2, p.112]`. (Note: the manual evaluates Eq. 7.17 with d = 0.16 ft, the depth measured from the pavement cross slope, per the definition of d in Eq. 7.17.)

## §7.3.3 Slotted Inlets in Sags
- Weir flow at depths below about **2 in**; orifice flow where depth at the upstream edge of the slot exceeds about **5 in**; transition between `[HEC22 §7.3.3, p.112]`.
- Capacity varies with flow depth, cross slope, slot width, and slot length `[HEC22 §7.3.3, p.112]`.
- **RECOMMENDED:** designers generally **avoid slotted drains in sags** because of susceptibility to clogging by debris `[HEC22 §7.3.3, p.112]`.

### Equation 7.20 — Slotted inlet, weir flow
```
Qi = Cw · sqrt(2g) · L · d^1.5
```
- Qi = intercepted flow, ft³/s (m³/s)
- Cw = weir coefficient; varies with depth and slot length, typical value approximately **0.31** `[HEC22 §7.3.3, p.113]`
- L = length of slot, ft (m)
- d = depth at curb measured from the normal cross slope, ft (m)
- g = 32.2 ft/s² (9.81 m/s²) `[HEC22 §7.3.3, p.112]`

### Equation 7.21 — Slotted inlet, orifice flow
```
Qi = Co · L · W · (2g·d)^0.5
```
- Co = orifice coefficient, typically **0.8**
- L = length of slot, ft (m)
- W = width of slot, ft (m)
- d = depth of water at slot, ft (m)
- g = 32.2 ft/s² (9.81 m/s²) `[HEC22 §7.3.3, p.113]`

### Example 7.7 — Slotted inlet in a sag (p.113)
**Objective:** slot length to limit maximum depth to 3.6 in (0.3 ft), no clogging. Given: W = 1.75 in (44.5 mm) (= 0.146 ft); Q = 4.9 ft³/s (0.14 m³/s).

| Step | Computation | Result |
|------|-------------|--------|
| 1. Length, weir (Eq. 7.20) | L = Qi/[(0.31)(64.4)^0.5(0.3^1.5)] = 4.9/((0.31)(64.4)^0.5(0.3^1.5)) | 12.0 ft |
| 2. Length, orifice (Eq. 7.21) | L = Qi/(0.8·W·(2g·d)^0.5) = 4.9/((0.8)(0.146)(2(32.2)(0.3))^0.5) | 9.6 ft |

**Solution:** weir flow controls because it yields the longest length; a **12 ft (3.7 m)** inlet is needed `[HEC22 §7.3.3, p.113]`.

## §7.3.4 Combination Inlets in Sags
- Combination inlets (§7.2.4) perform well in sags where hazardous ponding can occur. The curb-opening length can equal the grate length or extend beyond the grate on one or both ends (sweeper configuration) `[HEC22 §7.3.4, p.113]`.
- **Grate operating as weir (shallow ponding):** curb opening may be ignored; compute interception per §7.3.1 `[HEC22 §7.3.4, p.113]`.
- **Grate clogged/ineffective:** capacity depends only on the curb opening; compute per §7.3.2 `[HEC22 §7.3.4, p.113]`.
- **Both grate and curb opening in orifice flow (high ponding):** capacity = **sum** of the grate orifice flow (Eq. 7.15) and curb-opening orifice flow (Eq. 7.19), each computed independently. Find the depth by **trial and error** so the total equals design flow. Trial and error is also used for depth in the weir-to-orifice transition `[HEC22 §7.3.4, p.114]`.

### Example 7.8 — Combination inlet in a sag (pp.113–114)
**Objective:** depth at curb and spread for clog-free inlet and for 100% clogged grate.
Given: Q = 5.3 ft³/s (0.15 m³/s); Sx = 0.03 ft/ft. Grate P-1-7/8: W = 2 ft (0.61 m), L = 4 ft (1.22 m). Curb opening: L = 4 ft (1.22 m), h = 3.9 in (100 mm) = 0.325 ft `[HEC22 §7.3.4, p.114]`.

| Step | Computation | Result |
|------|-------------|--------|
| 1. Average depth over grate, no clogging (weir) | P = 2W + L = 2(2) + 4 = 8.0 ft; davg = [Qi/(Cw·P)]^0.67 = [5.3/{(3.0)(8.0)}]^0.67 (Cw·sqrt(2g) taken as 3.0) | davg = 0.36 ft |
| 2. Curb depth and spread | d = davg + Sx(W/2) = 0.36 + 0.03(2/2) = 0.39 ft; T = d/Sx = 0.39/0.03 | T = 13 ft |
| 3. Depth at curb, grate 100% clogged (orifice, Eq. 7.19) | Ao = L·h = 4(0.325) = 1.3 ft²; do = [Qi/(Co·Ao·(2g)^0.5)]² = [5.3/(0.67(1.3)(2(32.2))^0.5)]² = 0.576 ft; di = do + h/2 = 0.576 + 0.325/2 | di = 0.74 ft (in transition; orifice equation gives conservative depth) |
| 4. Spread | T = d/Sx = 0.74/0.03 | T = 24.7 ft |

**Solution:** depth at curb without clogging is 0.36 ft (0.11 m); with the grate clogged, 0.74 ft (0.23 m), approximately **twice** the unclogged depth, and the spread is also about twice as large. This supports the use of combination inlets at sags `[HEC22 §7.3.4, p.114]`.

## Design Procedure
1. Establish design flow Q and allowable spread/ponding depth at the sag; compute depth at curb d = T·Sx.
2. Choose inlet type; **RECOMMENDED** combination or curb-opening inlet over grate-only `[HEC22 §7.3, p.105]`.
3. Grate: compute average depth d = d2 − (W/2)·SW (or (d1+d2)/2); P = L + 2W; compute Qi (Eq. 7.14, weir) and Qi or d (Eq. 7.15, orifice, Ag = L·W·opening ratio from Table 7.5).
4. Curb opening: if d ≤ h use Eq. 7.16 (undepressed) or Eq. 7.17 (depressed, check Eq. 7.18); if d > ~1.4h use Eq. 7.19 with do per Figure 7.17; for L > 12 ft use Eq. 7.16.
5. Slotted: weir (Eq. 7.20) for d below ~2 in, orifice (Eq. 7.21) above ~5 in; avoid slots in sags.
6. Apply clogging: reduce perimeter (weir) and opening area (orifice) per §7.1.3.
7. In transition depths, run both weir and orifice equations: take the **lowest capacity** for a given depth, or the **highest depth** for a given flow.
8. Combination inlet: ignore the curb opening if grate weir flow controls; check the grate-clogged case using the curb opening alone; if both in orifice flow, sum the orifice flows by trial and error on depth.
9. Check resulting depth and spread against allowable values, and consider flanking inlets in long flat vertical curves.

## Key Points / Notes
- **Perimeter:** P for a grate at a curb is L + 2W; the curb side is disregarded `[HEC22 §7.3.1, p.106]`.
- **Average depth:** d across a grate is (d1 + d2)/2, not the curb depth d2 `[HEC22 §7.3.1, p.106]`.
- **Ao for curb opening = L × h** (Example 7.8 Step 3: 4 × 0.325 = 1.3 ft²) `[HEC22 §7.3.4, p.114]`.
- **Typical coefficients:** Cw = 0.37 (grate, undepressed curb), 0.29 (depressed curb), 0.31 (slot); Co = 0.67 (grate, curb), 0.8 (slot). These are HEC-22 typical values; agency-specific values may be substituted.
- **Clogging sensitivity (RECOMMENDED note):** effective perimeter and opening area clog to different degrees; Example 7.5 uses a single 50% factor for simplicity but the manual cautions against assuming equal effects `[HEC22 §7.3.1, p.107]`.
- Example 7.5 uses 50% clogging from the curb side; double 2 × 3 ft grate governs for weir, single 2 × 3 ft for orifice; weir controls `[HEC22 §7.3.1, p.108]`.
- Example 7.8: grate 100% clogged doubles depth and spread (0.36 to 0.74 ft; 13 to 24.7 ft) `[HEC22 §7.3.4, p.114]`.
- Example 7.8 Step 1 uses 3.0 for Cw·sqrt(2g) (0.37 × 8.02 = 2.97, rounded) `[HEC22 §7.3.4, p.114]`.
- Tilt-bar and curved vane grates perform poorly in sumps under orifice flow `[HEC22 §7.3.1, p.107]`.
- Cross-manual (from project spec, not stated in this PDF section): PGCo SWM Ch.8 (100-yr check at sag inlets; combination inlets standard at sags); MDOT HDM Ch.5 adopts the same weir/orifice equations and uses combination with flanking inlets at sags. Verify against those manuals before citing.

## Cross-References
- Internal HEC-22: §7.1.3 (clogging), §7.2 (inlets on grade, `ch07b_inlets_on_grade.md`), §7.2.4 (combination inlets), §7.4 (inlet location, flanking inlets in sags, `ch07d_inlet_location_median.md`), Ch.5 (spread, gutter flow, `ch05_pavement_drainage.md`).
- SWM Ch.8 (storm drain design); MDOT HDM Ch.5 (pavement drainage).
