# HEC22 Ch.5 — Roadway Pavement Drainage
**Source:** `docs/manuals/hif24006.pdf`
**Pages:** 37–58 (manual) · PDF pp. 69–90
**Section range:** §5.1 – §5.3.6

## Overview
Chapter 5 covers the pavement-side half of storm drain design: how much water may sit on the roadway (design frequency and spread), how the pavement geometry sheds water (hydroplaning, longitudinal grade, cross slope, special surface features), and how to compute flow, spread, velocity, and travel time in gutters and shallow swales. It draws on HEC-12 (FHWA 1984) and the AASHTO Drainage Manual (2014) `[HEC22 Ch.5, p.37]`. Its outputs (spread, gutter flow, gutter travel time) feed inlet design (Ch.7) and the time of concentration used in Rational Method hydrology (Ch.3).

## §5.1 Spread — Design Frequency and Check Storm

- Spread = width of pavement (outward from curb face) covered by water during rain. Allowable spread = maximum width covered during the design storm; designers also evaluate spread for a larger (less frequent) storm `[HEC22 §5.1, p.37]`.
- Criteria are set by State/local DOTs based on: functional class (and possibly volume within class), traffic speed (primary hydroplaning factor), existing/projected traffic volume, and cost/ROW/utility constraints `[HEC22 §5.1.1, p.37]`.
- Intermediate facilities (e.g., arterials without shoulders able to carry design runoff) are hardest to set; assess risk and cost of various spreads `[HEC22 §5.1.1, p.38]`.
- **RECOMMENDED** Table 5.1 gives example minimum design AEP and spread; use for selecting criteria `[HEC22 §5.1.1, p.38]`.
- **RECOMMENDED** For depressed sections and underpasses where ponded water leaves only through the storm drain system, consider additional criteria including a 0.02 AEP event. A more severe event, e.g., 0.01 AEP, at critical ponding locations is a "check storm" `[HEC22 §5.1.1, p.38]`.
- **RECOMMENDED** Use a check storm whenever runoff could cause severe flooding in less frequent (larger) events, e.g., a series of inlets terminating at a sag vertical curve `[HEC22 §5.1.2, p.38]`.
- Check storm frequency is chosen on the same basis as the design storm (consequence of exceeding design spread, ponding potential). Where no significant ponding can occur, check storms are typically unnecessary. Where consequences are unacceptable, consider risk-based design (FHWA 2016) `[HEC22 §5.1.2, p.39]`.
- Check-storm spread criteria are set by each State/locality. **RECOMMENDED** examples: 1) one lane open to traffic (lane may be partially or fully covered at a depth drivers can drive through at reduced speed); 2) one lane free of water `[HEC22 §5.1.2, p.39]`.

### Table 5.1. Example minimum design frequency and spread. `[HEC22 §5.1.1, p.38]`

| Road Classification | Context | Design Frequency (AEP) | Design Spread |
|---|---|---|---|
| Interstate | Varies | 0.02 | Shoulder |
| Principal arterial (divided or bi-directional) | Design speed < 45 mph | 0.1 | Shoulder + 3 ft |
| Principal arterial (divided or bi-directional) | Design speed > 45 mph | 0.1 | Shoulder |
| Principal arterial (divided or bi-directional) | Sag vertical curve | 0.02 | Shoulder + 3 ft |
| Major or minor collector | Design speed < 45 mph | 0.1 | 1/2 Driving Lane |
| Major or minor collector | Design speed > 45 mph | 0.1 | Shoulder |
| Major or minor collector | Sag vertical curve | 0.1 | 1/2 Driving Lane |
| Local streets | Low ADT | 0.2 | 1/2 Driving Lane |
| Local streets | High ADT | 0.1 | 1/2 Driving Lane |
| Local streets | Sag Point | 0.1 | 1/2 Driving Lane |

AEP to return period: 0.02 = 50-yr; 0.1 = 10-yr; 0.2 = 5-yr; 0.01 = 100-yr check storm.

## §5.2 Surface Drainage

Avoid flat surfaces. Water film depth on pavement grows with flow-path length, surface texture, slope, and rainfall intensity; deeper film raises hydroplaning potential `[HEC22 §5.2, p.39]`.

### §5.2.1 Hydroplaning
- Hydroplaning (full dynamic) can occur at **55 mph with 0.08 in water depth**; may occur at lower speeds/depths depending on conditions `[HEC22 §5.2.1, p.39]`.
- Function of water depth, geometry, vehicle speed, tread depth, tire inflation pressure, and pavement texture `[HEC22 §5.2.1, p.40]`.
- **RECOMMENDED** mitigation in problem areas `[HEC22 §5.2.1, p.40]`:
  - Shorten drainage path lengths of flow over pavement.
  - Increase surface texture depth (grooved concrete, asphalt-aggregate surface treatment/chip seal).
  - Use open-graded asphalt (prevents hydrostatic pressure buildup).
  - Add drainage structures to capture water and reduce film thickness.
- Detailed methods: AASHTO Model Drainage Manual (2000); NASEM (2021) `[HEC22 §5.2.1, p.40]`.

### §5.2.2 Longitudinal Grade
- AASHTO Policy on Geometric Design (2018) sets suggested minimum longitudinal grades; contains criteria for NHS projects per 23 CFR 625.3(b), 625.4(a) `[HEC22 §5.2.2, p.40]`.
- A minimum gradient matters more for curbed than uncurbed pavement; flat gradients on uncurbed pavement can cause spread problems if vegetation builds up at the edge `[HEC22 §5.2.2, p.40]`.
- **RECOMMENDED** desirable gutter grade >= **0.5%** for curbed pavement; **absolute minimum 0.3%**. In very flat terrain use a rolling profile or warp the cross slope to create rolling gutter profiles (TxDOT 2019) `[HEC22 §5.2.2, p.40]`.
- **RECOMMENDED** in sag vertical curves keep >= **0.3%** within **50 ft** of the low point (grade passes through zero at the low point). Achieved when **K <= 167 ft/percent (50 m/percent, SI)** `[HEC22 §5.2.2, p.40]`.

### Equation (5.1) — Vertical curve constant `[HEC22 §5.2.2, p.40]`
```
K = L / (G2 - G1)
```
- K = vertical curve constant, ft/percent (m/percent)
- L = horizontal length of curve, ft (m)
- G1, G2 = grades of roadway, percent (enter as percent; do NOT convert to ft/ft)
- Limit for sag drainage: K <= 167 ft/percent (50 SI).

### §5.2.3 Cross (Transverse) Slope
- AASHTO Policy gives acceptable cross-slope ranges (Table 5.2) balancing drainage (steeper) against driver comfort/safety (flatter) `[HEC22 §5.2.3, p.41]`.
- Cross slopes <= **2%** have little effect on steering effort or vehicle stability; in intense-rainfall areas **2.5%** may be used `[HEC22 §5.2.3, p.41]`.

#### Table 5.2. Typical pavement cross slopes. `[HEC22 §5.2.3, p.41]`

| Surface Type * | Range in Rate of Surface Slope, ft/ft (m/m) |
|---|---|
| High-type surface (2-lanes) | 0.015 - 0.020 |
| High-type surface (3 or more lanes, each direction) | 0.015 – 0.04 (increase 0.005 to 0.010 per lane) |
| Intermediate-type surface | 0.015 - 0.030 |
| Low-type surface | 0.020 - 0.060 |
| Bituminous or concrete shoulders | 0.020 - 0.060 |
| Shoulders with curbs | >= 0.040 |

*High-, intermediate-, and low-type surfaces describe the relative heights of skid-resisting surface textural elements.

#### Lessons from Experience: Avoiding Slippery Slopes `[HEC22 §5.2.3, p.41]`
- **RECOMMENDED** Where three or more lanes slope the same direction, increase cross slope of the lowest (outer) lanes: slope the two lanes adjacent to the crown at typical slope, then increase successive lanes (or portions) by **0.5 to 1% per lane**, not exceeding **4% total** cross slope.
- **RECOMMENDED** With depressed medians, slope inside lanes toward the median if conditions warrant; avoid introducing median water onto travel lanes.
- **RECOMMENDED** Increase cross slope in vertical curves where grade passes through zero and in flat sections where grade is small.
- **RECOMMENDED** Slope shoulders to drain away from the pavement, except with raised, narrow medians and in superelevated curves. Shoulders with greater cross slope than the roadway help reduce water depth in travel lanes.

### §5.2.4 Surface Conveyance `[HEC22 §5.2.4, p.42]`
- **Curb and gutter (§5.2.4.1):** curbs typically at outside pavement edge on low-speed facilities, sometimes adjacent to shoulders on moderate/high-speed facilities. Purposes: contain runoff and keep it from adjacent property, prevent fill-slope erosion, delineate pavement, enable orderly development of adjacent property, redirect errant vehicles. Gutters often share pavement cross slope or are steeper than the shoulder/adjacent lane. Where curbs are not needed for traffic control, shallow ditches at the pavement edge give channel capacity independent of pavement spread. Provide alternative paths for runoff from cut slopes where practical.
- **Roadside and median channels (§5.2.4.2):** used with uncurbed sections and in depressed sections/cut swales with sufficient ROW and infrequent driveways/intersections; ROW and access often preclude them on urban arterials. Slope median areas and inside shoulders to a center swale to keep median runoff off travel lanes, particularly for high-speed facilities and more than two lanes per direction. See Ch.6 `[HEC22 §5.2.4.2, p.42]`.

### §5.2.5 Other Surface Features Affecting Drainage

#### §5.2.5.1 Bridge Decks `[HEC22 §5.2.5.1, pp.42–43]`
- Challenges: deck steel corrodes from deicing chemicals (drain treated water away); decks freeze before roadways; deck gutters may have lower capacity (flatter cross slopes); parapet rails accumulate debris; scuppers/deck drains have smaller openings and clog easily; no auxiliary lanes or extra width beyond travel lanes; bridges over water may face water quality restrictions on direct discharge; bridges over land may need to convey water to a safe discharge location.
- **RECOMMENDED** Intercept and redirect gutter flow from the approach roadway before it reaches the bridge. **RECOMMENDED** avoid zero longitudinal grades and sag vertical curves on bridges. HEC-21 covers bridge deck drainage in detail (FHWA 1993).

#### §5.2.5.2 Median Barriers `[HEC22 §5.2.5.2, p.43]`
- Slope shoulders adjacent to median barriers toward the center so drainage does not cross travel lanes.
- Provide inlets or slotted drains to collect water against barriers at low points or where spread exceeds allowable on grade.
- On superelevated curves provide inlets to collect water before it is redirected back onto the roadway by the superelevated geometry.

#### §5.2.5.3 Superelevated Horizontal Curves `[HEC22 §5.2.5.3, pp.43–45]`
- Maximum superelevation rates (State DOT examples): **8%** in temperate areas where snow/ice is uncommon; **6%** where snow and ice are common `[HEC22 §5.2.5.3, p.43]`.
- Transition from normal crown to full superelevation begins before the horizontal curve; full superelevation is achieved within the curve (Figure 5.1: normal crown 0.02/0.02 -> outer lane 0.0 -> reverse 0.02 -> 0.04 -> full 0.06 both lanes, curve to the left) `[HEC22 §5.2.5.3, pp.43–44]`.
- Drainage challenges: increased contributing runoff when all lanes drain to one side; flat cross slope during transition; low/flat gutter grades `[HEC22 §5.2.5.3, p.43]`.
- At the cross-slope zero crossing of the right (outer) lane, ponding can occur and available inlet head is zero; flow is then governed by longitudinal grade only. Where longitudinal grade is also zero at that location, water builds up on the pavement `[HEC22 §5.2.5.3, pp.44–45]`.
- **RECOMMENDED** avoid directing water across the roadway from the outer side to the inner side of the curve `[HEC22 §5.2.5.3, p.45]`.
- Gutter profile grade and roadway profile grade change at different rates in a transition. Rotation about centerline or outer edge can depress the inner gutter profile (cross slope past normal crown at full superelevation), increasing spread and runoff depth on the inner side. Rotation about either edge produces a "hump"/"dip" in the centerline profile `[HEC22 §5.2.5.3, p.45]`.
- **RECOMMENDED** coordinate drainage and geometric designers: consider profile grade line, gutter grades, and axis of rotation to avoid flat areas and cross-road flow `[HEC22 §5.2.5.3, p.45]`.

#### §5.2.5.4 Roundabouts `[HEC22 §5.2.5.4, pp.45–46]`
- Approach roadways typically have center crown with **0.02** cross slopes. The circulatory roadway has an **adverse superelevation** (sloping from the outside of the curve rather than the inside) throughout, directing water toward the outside of the roundabout `[HEC22 §5.2.5.4, p.45]`.
- **RECOMMENDED** The central island should be **elevated** in all classifications (mini, single-lane, multi-lane). If not elevated, cross slope toward the central island causes ponding near the island and drainage structures will be needed (NASEM 2010) `[HEC22 §5.2.5.4, p.45]`.
- Multi-lane roundabouts have wider pavement and longer accumulation distances. Larger outer circumference mitigates depth buildup as flow moves to the outer edge. Low speeds mitigate hydroplaning even where ponding depth exceeds that tolerable on other facilities `[HEC22 §5.2.5.4, p.45]`.
- Outer-edge gutter design controls spread; gutters direct water to inlets within the roundabout or to gutters on connected roadways `[HEC22 §5.2.5.4, p.46]`.

#### §5.2.5.5 Porous Pavement `[HEC22 §5.2.5.5, p.46]`
- Used mainly for runoff quality. Does not generally affect runoff quantity for moderate to large design events (small volume redirected through pavement); may have some effect on smaller storms (Harvey and Smith 2018).

## §5.3 Flow in Gutters

Gutter = structure at roadway edge conveying runoff; may include part or all of a travel lane. Figure 5.2 (p.46) defines the sections `[HEC22 §5.3, p.46]`:
- **Conventional curb and gutter:** (a.1) Uniform, (a.2) Composite, (a.3) Parabolic. Triangular shape with curb as near-vertical leg.
- **Shallow swale:** (b.1) V-shape, (b.2) V-shape median, (b.3) Circular; often in paved median areas.
- Symbols (Fig. 5.2): T = total spread; W = width of depressed gutter section; Ts = spread beyond the depressed section (T - W); Sx = pavement cross slope; Sw = cross slope of depressed section; a = gutter depression; Qw/Qs = flow in depressed/side section. Parabolic: B = width to crown, H = crown height, y = ax - bx^2, a = 2H/B, b = H/B^2. V-sections: points A, B, C, D with slopes Sx1, Sx2, Sx3, T' = hypothetical spread within the V.

### §5.3.1 Capacity Relationship `[HEC22 §5.3.1, p.47]`
Izzard (1946): hydraulic radius in Manning's does not adequately describe a gutter cross-section when top width can exceed 40x the curb depth; use the modified Manning's equation. Curb-face resistance is **neglected** (negligible); do not add curb-face wetted perimeter.

#### Equation (5.2) — Gutter flow
```
Q = (Ku/n) · Sx^1.67 · SL^0.5 · T^2.67
```
- Q = flow rate, ft³/s (m³/s)
- Ku = **0.56 (CU)**, **0.376 (SI)**
- n = Manning's coefficient (Table 5.3)
- Sx = cross slope, ft/ft (m/m)
- SL = longitudinal grade, ft/ft (m/m)
- T = width of flow (spread), ft (m)

#### Equation (5.3) — Gutter velocity
```
V = (2Ku/n) · Sx^0.67 · SL^0.5 · T^0.67
```
- V = velocity, ft/s (m/s); Ku, n, Sx, SL, T as in Eq. 5.2 (Ku = 0.56 CU, 0.376 SI).

#### Equation (5.4) — Spread from flow
```
T = [ Q·n / (Ku · Sx^1.67 · SL^0.5) ]^0.375
```
- Ku = 0.56 (CU), 0.376 (SI). Spread and flow depth at the curb are used as criteria for inlet spacing.

#### Table 5.3. Manning's n for street and pavement gutters (FHWA 1977). `[HEC22 §5.3.1, p.47]`

| Type of Gutter or Pavement | Manning's n * |
|---|---|
| Concrete gutter, troweled finish | 0.012 |
| Asphalt pavement: smooth texture | 0.013 |
| Asphalt pavement: rough texture | 0.016 |
| Asphalt pavement: smooth texture with concrete gutter | 0.013 |
| Asphalt pavement: rough texture with concrete gutter | 0.015 |
| Concrete pavement: float finished | 0.014 |
| Concrete pavement: broom finished | 0.016 |

*For gutters with small slope, where sediment may accumulate, **increase "n" by 0.002**.

### §5.3.2 Conventional Curb and Gutter Sections `[HEC22 §5.3.2, p.48]`
- Short near-vertical curb face plus a toe section sloped up to form the gutter invert. Gutters begin at the inside base of the curb and typically extend **1.0 to 3.0 ft** toward the centerline. Most commonly uniform.

#### §5.3.2.1 Uniform Cross Slope — Eq. 5.2 to 5.4 apply directly.

**Example 5.1 — Computation of triangular gutter flow** `[HEC22 §5.3.2.1, p.48]`
- Objective: spread for Q = 1.8 ft³/s (0.051 m³/s); gutter flow for spread 8.2 ft (2.5 m).
- Given: SL = 0.010 ft/ft; Sx = 0.020 ft/ft; n = 0.016.
- *Step 1. Compute spread, T, using equation 5.4.*
  `T = [(Q n)/(Ku Sx^1.67 SL^0.5)]^0.375 = [(1.8)(0.016)/{(0.56)(0.020)^1.67(0.010)^0.5}]^0.375 = 9.0 ft`
- *Step 2. Compute Q using equation 5.2.*
  `Q = (Ku/n) Sx^1.67 SL^0.5 T^2.67 = (0.56/0.016)(0.020)^1.67(0.010)^0.5(8.2)^2.67 = 1.4 ft³/s`
- Solution: spread for 1.8 ft³/s is 9.0 ft (2.7 m); flow at spread 8.2 ft (2.5 m) is 1.4 ft³/s (0.040 m³/s).

#### §5.3.2.2 Composite Gutters `[HEC22 §5.3.2.2, p.48]`
- Gutter depressed relative to adjacent pavement slope. **RECOMMENDED/common practice:** use composite sections as flow approaches a storm drain inlet; depressed gutters can be a hazard to bicycle traffic.
- Total flow splits into depressed-section flow Qw and side-section flow Qs.

#### Equations (5.5) and (5.6) — Flow split `[HEC22 §5.3.2.2, p.48]`
```
Qw = Q · Eo                      (5.5)
Qs = Q · (1 - Eo)                (5.6)
```
- Q = total gutter flow, ft³/s (m³/s)
- Qw = flow in depressed section of gutter, ft³/s (m³/s)
- Qs = flow in gutter section above (beside) the depressed section, ft³/s (m³/s)
- Eo = ratio of flow in the depressed section (usually the width of a grate) to total gutter flow

#### Equation (5.7) — Depressed-section flow ratio `[HEC22 §5.3.2.2, p.49]`
```
Eo = 1 / { 1 + (Sw/Sx) / [ (1 + (Sw/Sx) / ((T/W) - 1))^2.67 - 1 ] }
```
- Sw = cross slope in the depressed section, ft/ft (m/m); Sx = pavement cross slope; T = total spread, ft; W = width of depressed section, ft.
- **No closed-form solution for T**; solve iteratively (see Example 5.2, Part B).

#### Equation (5.8) — Depressed section cross slope `[HEC22 §5.3.2.2, p.49]`
```
Sw = Sx + a / W
```
- a = gutter depression, ft (m) (convert inches to ft: a/12). W = depressed width, ft (m).

**Example 5.2 — Composite gutter flow** `[HEC22 §5.3.2.2, pp.49–51]`
- Objective: A) flow at spread 8.2 ft (2.5 m); B) spread at Q = 4.2 ft³/s (0.12 m³/s).
- Given (Fig. 5.2 a.2): W = 2 ft (0.61 m); SL = 0.01; Sx = 0.02; n = 0.016; a = 2 in (51 mm).
- **Part A (flow for given spread)**
  - *Step A1. Compute Sw and Ts.* `Sw = a/W + Sx = [(2)/(12)]/(2) + 0.020 = 0.103 ft/ft`; `Ts = T - W = 8.2 - 2.0 = 6.2 ft`
  - *Step A2. Compute Qs from Eq. 5.2 using Ts.* `Qs = (0.56/0.016)(0.02)^1.67(0.01)^0.5(6.2)^2.67 = 0.66 ft³/s`
  - *Step A3. Determine gutter flow Q.* `T/W = 8.2/2 = 4.10`; `Sw/Sx = 0.103/0.020 = 5.15`; Eq. 5.7 gives `Eo = 0.7`; Eq. 5.6: `Q = Qs/(1 - Eo) = 0.66/(1 - 0.70) = 2.3 ft³/s`
- **Part B (spread for given flow) — iteration loop**
  - *B1.* Select initial estimate of Qs (no direct solution): Qs = 1.4 ft³/s.
  - *B2.* `Qw = Q - Qs = 4.2 - 1.4 = 2.8 ft³/s`
  - *B3.* `Eo = Qw/Q = 2.8/4.2 = 0.67`; `Sw/Sx = 0.103/0.020 = 5.15`; solve Eq. 5.7 for T/W: `T/W = 4.48`
  - *B4.* `T = W(T/W) = 2.0(4.48) = 9.0 ft`
  - *B5.* `Ts = T - W = 9.0 - 2.0 = 7.0 ft`
  - *B6.* Eq. 5.2 for Qs with computed Ts: `Qs = (0.56/0.016)(0.02)^1.67(0.01)^0.5(7.0)^2.67 = 0.92 ft³/s`
  - *B7.* Compare: assumed 1.4 > computed 0.92, not close; try again.
  - *B8.* New assumed Qs = 1.85 ft³/s: `Qw = 4.2 - 1.85 = 2.35`; `Eo = 2.35/4.2 = 0.56`; `Sw/Sx = 5.15`; `T/W = 5.55`; `T = 2.0(5.55) = 11.1 ft`; `Ts = 11.1 - 2.0 = 9.1 ft`; `Qs = 1.85 ft³/s`; assumed = computed, done.
- Solution: A) Q = 2.3 ft³/s (0.065 m³/s); B) T = 11.1 ft (3.38 m).

#### §5.3.2.3 Gutters with Curved Sections `[HEC22 §5.3.2.3, p.51]`
- Older streets may have curved (parabolic) pavement/gutters; discharge-spread or discharge-depth relationships for one configuration do not transfer to another with different crown height or half-width. Appendix B has procedures for conveyance curves of parabolic sections (not summarized here).

### §5.3.3 Shallow Swale Sections `[HEC22 §5.3.3, p.51]`
Used where traffic control does not demand curbs (e.g., fill sections to protect embankment from erosion). Small swales may have enough capacity to carry flow to a point suitable for interception.

#### §5.3.3.1 V-Sections

##### Equation (5.9) — Equivalent cross slope of V-section `[HEC22 §5.3.3.1, p.51]`
```
Sx = (Sx1 · Sx2) / (Sx1 + Sx2)
```
- Sx1, Sx2 = cross slopes of the two legs of the V, ft/ft (m/m). Use the resulting Sx in Eq. 5.2 / 5.4.
- **Limit:** valid only while the flow stays within the V (between Sx1 and Sx2). If spread exceeds the V, use the iterative weighted-slope approach (Example 5.3) or composite approach (Example 5.4) `[HEC22 §5.3.3.1, pp.51–53]`.

**Example 5.3 — V-shaped roadside shoulder gutter** `[HEC22 §5.3.3.1, pp.51–52]`
- Objective: spread for Q = 1.77 ft³/s (0.050 m³/s).
- Given (Fig. 5.2 b.1): SL = 0.01; Sx1 = 0.25; Sx3 = 0.02; n = 0.016; Sx2 = 0.04; TBC = 2.0 ft (0.61 m).
- *Step 1.* Sx assuming all flow within V: `Sx = (0.25)(0.04)/(0.25 + 0.04) = 0.0345 ft/ft` (the text cites "equation 5.8"; the equation is 5.9)
- *Step 2.* Hypothetical spread T': `T' = [(1.77)(0.016)/{(0.56)(0.0345)^1.67(0.01)^0.5}]^0.375 = 6.4 ft`
- *Step 3.* Check T' within V: `dB = TBC·Sx2 = (2)(0.04) = 0.08 ft`; `TAB = dB/Sx1 = 0.08/0.25 = 0.32 ft`; `TAC = TAB + TBC = 2.32 ft`. 2.32 < T', so spread falls outside the V; iterate.
- *Step 4.* Depth at C and initial TBD: `yC = dB - TBC(Sx2)`; initial dB from `(dB/0.25) + (dB/0.04) = 6.4 ft -> dB = 0.22 ft`; `yc = 0.22 - (2.0)(0.04) = 0.14 ft`; `Ts = yc/Sx3 = 0.14/0.02 = 7 ft`; `TBD = Ts + TBC = 9 ft`.
- *Step 5.* Weighted slope for Sx2 and Sx3 over TBD: `[(2.0)(0.04) + (7.0)(0.02)]/9.0 = 0.024 ft/ft`; Eq. 5.9: `Sx = (0.25)(0.024)/(0.25 + 0.024) = 0.022 ft/ft`.
- *Step 6.* Eq. 5.4: `T = [(1.77)(0.016)/{(0.56)(0.022)^1.67(0.01)^0.5}]^0.375 = 8.5 ft` < assumed 9.0; assume TBD = 8.3 ft and repeat.
- *Step 5 (repeated).* `[(2.0)(0.04) + (6.3)(0.02)]/8.30 = 0.0248`; `Sx = (0.25)(0.0248)/(0.25 + 0.0248) = 0.0226 ft/ft`.
- *Step 6 (repeated).* `T = [(1.77)(0.016)/{(0.56)(0.0226)^1.67(0.01)^0.5}]^0.375 = 8.31 ft`. Close to assumed; OK.
- Solution: spread T = 8.31 ft.

**Example 5.4 — V-shaped median shallow swale** `[HEC22 §5.3.3.1, pp.53–54]`
- Objective: A) spread for Q = 24.7 ft³/s (0.70 m³/s); B) flow for spread 23.0 ft (7.0 m).
- Given (Fig. 5.2 b.2): TAB = 3.28 ft (1 m); TBC = 3.28 ft (1 m); SL = 0.01; n = 0.016; Sx1 = 0.25; Sx2 = 0.25; Sx3 = 0.04.
- **Part A (spread from flow)**
  - *A1.* Assume spread within middle V: `Sx = (0.25)(0.25)/(0.25 + 0.25) = 0.125 ft/ft`
  - *A2.* Eq. 5.4: `T = [(24.7)(0.016)/{(0.56)(0.125)^1.67(0.01)^0.5}]^0.375 = 7.65 ft`; T is outside Sx1 and Sx2, so iterate.
  - *A3.* **Symmetry move:** the median is symmetric about the swale invert, so treat **one half** as a composite section (depressed width W = TAB = 3.28 ft; side section slope Sx3) and solve for T' = half the total spread. Half flow: `Q' = 1/2 Q = 0.5(24.7) = 12.4 ft³/s`.
  - *A4.* Try `Q's = 1.8 ft³/s`; `Q'w = Q' - Q's = 12.4 - 1.8 = 10.6 ft³/s`.
  - *A5.* `E'o = Q'w/Q' = 10.6/12.4 = 0.85`; `Sw/Sx = Sx2/Sx3 = 0.25/0.04 = 6.25`; `W/T' = 0.33` by trial and error (Eq. 5.7; the text cites Eq. 5.5).
  - *A6.* `T' = W/(W/T') = 3.28/0.33 = 9.94 ft`.
  - *A7.* `Ts = T' - W = 9.94 - 3.28 = 6.66 ft`.
  - *A8.* Eq. 5.2 with Sx3: `Q's = (0.56/0.016)(0.04)^1.67(0.01)^0.5(6.66)^2.67 = 2.56 ft³/s`.
  - *A9.* Assumed 1.8 < computed 2.56; try again.
  - Repeat with `Q's = 0.40` (the text prints "0.04"; later check uses 0.40): `Q'w = 12.0`; `E'o = 0.97`; `Sw/Sx = 6.25`; `W/T' = 0.50` by iteration; `T' = 6.56 ft`; `Ts = 1.0 ft`; `Qs = 0.39 ft³/s`, close to 0.40 assumed, OK. `T = 2T' = 2(6.56) = 13.12 ft`.
- **Part B (flow from spread)**
  - *B1.* Half-section: `T' = T/2 = 23/2 = 11.5 ft`; `Ts = T' - 3.28 = 8.22 ft`.
  - *B2.* Eq. 5.2: `Qs = (0.56/0.016)(0.04)^1.67(0.01)^0.5(8.22)^2.67 = 4.56 ft³/s`.
  - *B3.* `T'/W = 11.5/3.28 = 3.5`; `Sw/Sx = 0.25/0.04 = 6.25`; `Eo = 1/{1 + (6.25)/[(1 + 6.25/(3.5 - 1))^2.67 - 1]}` (text prints 3.5-3.28 in the denominator term; the quantity is T'/W - 1) `= 0.814`; `Q' = Q's/(1 - 0.814) = 4.56/(1 - 0.814) = 24.5 ft³/s`; `Q = 2Q' = 49 ft³/s`.
- Solution: A) spread 13.12 ft (4.0 m); B) flow 49 ft³/s (1.4 m³/s).

#### §5.3.3.2 Circular Sections `[HEC22 §5.3.3.2, pp.54–55]`

##### Equation (5.10) — Circular gutter depth ratio
```
d/D = Ku · [ (Q·n) / (D^2.67 · SL^0.5) ]^0.488
```
- d = depth of flow in circular gutter, ft (m)
- D = diameter of circular gutter, ft (m)
- Ku = **0.972 (CU)**, **1.179 (SI)** (differs from the Eq. 5.2 Ku; do not cross-apply)
- Q = ft³/s (m³/s); n = Manning's; SL = ft/ft (m/m)

##### Equation (5.11) — Top width (chord)
```
Tw = 2 · [ r² - (r - d)² ]^0.5
```
- Tw = width of circular gutter section, ft (m); r = radius of circular gutter, ft (m); d = depth, ft (m).

**Example 5.5 — Circular channels** `[HEC22 §5.3.3.2, p.55]`
- Objective: flow depth and top width. Given (Fig. 5.2 b.3): D = 4.92 ft (1.5 m); SL = 0.01; n = 0.016; Q = 17.6 ft³/s (0.50 m³/s).
- *Step 1.* `d/D = (0.972)[((17.6)(0.016))/((4.92)^2.67(0.01^0.5))]^0.488 = 0.20`; `d = 4.92(0.20) = 0.98 ft`.
- *Step 2.* `Tw = 2[(2.46)² - (2.46 - 0.98)²]^1/2 = 3.93 ft`.
- Solution: depth 0.98 ft (0.3 m); top width 3.93 ft (1.2 m).

### §5.3.4 Flow in Sag Vertical Curves `[HEC22 §5.3.4, p.55]`
- **REQUIRED check (as stated):** gutter flow approaching a sag low point can exceed allowable spread because gutter slope continually decreases; check spread. If spread exceeds design values, add inlets upstream to reduce flow reaching the low point (see Ch.7).
- Where a negative grade transitions to a flatter grade, spread can increase because gutter conveyance decreases.

### §5.3.5 Relative Flow Capacities `[HEC22 §5.3.5, pp.55–56]`
- Composite (depressed) gutter in Examples 5.1/5.2 has capacity **70% greater** than a straight cross slope with all other parameters equal `[p.55]`.
- Define `K1 = n / (Ku · SL^0.5 · T^2.67)`, so `Sx^1.67 = K1·Q`; similar transformations for SL and T.

#### Equations (5.12) – (5.14) — Relative capacity
```
(Sx1/Sx2)^1.67 = Q1/Q2           (5.12)  cross slope
(SL1/SL2)^0.5  = Q1/Q2           (5.13)  longitudinal slope
(T1/T2)^2.67   = Q1/Q2           (5.14)  spread
```
- Subscripts 1, 2 denote two conditions; other parameters held constant.
- Figure 5.3 (p.57, log-log chart of Q1/Q2 vs T1/T2, Sx1/Sx2, SL1/SL2; reference only): spread has the steepest line (exponent 2.67), then cross slope (1.67), then longitudinal slope (0.5). Cross slope strongly affects capacity relative to SL: **4% cross slope carries 10x the capacity of 1%, and 3.2x that of 2%** `[p.56]`. Designers have little latitude to vary SL because grade changes are frequent.

### §5.3.6 Gutter Flow Time `[HEC22 §5.3.6, pp.56–58]`
Gutter flow time is a component of time of concentration to an inlet (feeds Ch.3 Rational Method Tc). Velocity and flow vary along the gutter, so use an average velocity from integrating Manning's (Appendix B derivation).

#### Equation (5.15) — Average gutter velocity
```
Va = Ku · KG · [ (T2^2.67 - T1^2.67) / (T2² - T1²) ]
```
- Va = average velocity in gutter between T1 and T2, ft/s (m/s)
- T1 = upstream spread, ft (m); T2 = downstream spread, ft (m)
- KG = gutter geometry parameter (Eq. 5.16)
- Ku = **0.84 (CU)**, **0.564 (SI)** (flow-time constant; distinct from the 0.56/0.376 gutter-discharge Ku)

#### Equation (5.16) — Gutter geometry parameter
```
KG = (SL^0.5 · Sx^0.67) / n
```

**Example 5.6 — Gutter flow time** `[HEC22 §5.3.6, pp.57–58]`
- Objective: travel time for inlet spacing 330 ft (100 m). Given triangular gutter: T1 = 3.28 ft (1.0 m); T2 = 9.84 ft (3.0 m); SL = 0.03; Sx = 0.02; n = 0.016.
- *Step 1. Gutter geometry parameter (Eq. 5.16).* `KG = (0.03^0.5 · 0.02^0.67)/0.016 = 0.79`
- *Step 2. Average velocity (Eq. 5.15).* `Va = Ku KG [((9.84)^2.67 - (3.28)^2.67)/((9.84)² - (3.28)²)] = (0.83)(0.79)[...] = 3.22 ft/s`
- *Step 3. Travel time.* `t = L/V = 330/3.22/60 = 1.7 min`
- Solution: travel time between the two spread locations is 1.7 minutes.

## Design Procedure (spread check at a gutter)
1. Select design AEP and allowable spread from agency criteria (Table 5.1 as example); select check storm AEP where ponding is possible `[HEC22 §5.1, pp.37–39]`.
2. Establish gutter grade SL (>= 0.5% desirable, 0.3% minimum; K <= 167 in sags) and cross slope Sx (Table 5.2) `[HEC22 §5.2, pp.40–41]`.
3. Select Manning's n from Table 5.3 (add 0.002 for small slope with sediment) `[HEC22 §5.3.1, p.47]`.
4. Compute design Q (Rational Method, Ch.3).
5. Uniform gutter: solve spread with Eq. 5.4 (or Q with Eq. 5.2). Composite gutter: iterate with Eq. 5.5–5.8. V-swale: Eq. 5.9 with weighted-slope iteration. Circular: Eq. 5.10–5.11.
6. Compare spread with allowable; if exceeded, add inlets, steepen Sx, or use composite gutter (Ch.7).
7. Check sag low points and superelevation transitions for ponding.
8. Compute gutter flow time with Eq. 5.15–5.16 for Tc.

## Key Points / Notes
- Eq. 5.2 is Izzard's modified Manning's equation; curb-face resistance is neglected.
- SL and Sx are ft/ft; K in Eq. 5.1 is ft/percent (do not convert percent to decimal).
- Three Ku constants appear and are not interchangeable: 0.56 / 0.376 (Eq. 5.2–5.4), 0.972 / 1.179 (Eq. 5.10), 0.84 / 0.564 (Eq. 5.15).
- Source discrepancy: Eq. 5.15 states Ku = 0.84 (CU) but Example 5.6 uses 0.83 and obtains 3.22 ft/s `[HEC22 §5.3.6, p.58]`. Using 0.84 gives about 3.27 ft/s (t about 1.7 min either way).
- Source typographical slips in worked examples: Ex. 5.3 Step 1 cites "equation 5.8" (should be 5.9) and Step 5 repeated cites "equation 5.6"; Ex. 5.4 Step A5 cites "equation 5.5" (Eq. 5.7 is used); Ex. 5.4 assumed Q's printed "0.04" (0.40 is used in the check).
- Eq. 5.7 has no closed-form solution for T; Example 5.2 Part B steps B1–B8 is the canonical iteration.
- Sx (cross slope) has the strongest effect on gutter capacity per unit change after spread; designers rarely have freedom to change SL.
- Flags (project triggers): FHWA/AASHTO criteria apply to NHS projects per 23 CFR 625; no Chesapeake Bay Critical Area, NPDES, or FEMA triggers are stated in this chapter.
- Cross-manual: PGCo SWM Ch.8 uses Rational Method and Manning's but does not set pavement spread criteria; use Table 5.1 style values for State highway work in PG County. MDOT SHA HDM covers pavement drainage and inlets for State highways and uses the same AASHTO K <= 167 sag criterion and composite-gutter approach (verify against HDM text). Table 5.1 AEPs correspond to 50-, 10-, and 5-yr events; PGCo SWM uses the 10-yr storm for minor storm drain design with a 100-yr check.
- Gutter flow time (Eq. 5.15) feeds Tc in Ch.3 (Rational Method), same Tc usage as SWM §8.2.1 and MDOT HDM §2.7.

## Cross-References
- Internal HEC-22: Ch.3 (hydrology, Tc), Ch.6 (roadside and median channels), Ch.7 (inlets; sag spread control), Appendix B (parabolic section conveyance curves; Eq. 5.15 derivation).
- External: AASHTO Policy on Geometric Design (2018); AASHTO Model Drainage Manual (2000, 2014); HEC-12 (FHWA 1984); HEC-21 (bridge deck drainage, FHWA 1993); NASEM (2010, 2021); TxDOT (2019).
- SWM Ch.8 (storm drain), SWM §8.2.1 (Rational Method); MDOT HDM §2.7, MDOT HDM pavement drainage chapter.
