# HEC-22 Ch.9 — Storm Drain Conduits: Hydraulics (§9.1)
**Source:** `docs/manuals/hif24006.pdf`
**Pages:** 137–156 (HEC22 manual pages; PDF pp.169–188)

## Overview
Section 9.1 sets the hydraulic basis for storm drain conduit design: the steady-uniform-flow assumption, open channel versus pressure flow philosophy, Manning's capacity for circular pipe, EGL/HGL concept, outfall/tailwater treatment, and every energy loss component needed to build the EGL/HGL upstream from the outfall (friction, exit, bend, transition, junction, and inlet/access hole losses). Two access hole methods are given: the Approximate Method (preliminary crown-drop sizing only) and the FHWA direct (non-iterative) method used for the final EGL/HGL. For PGCo design this is the calculation backbone for checking surcharge and freeboard at inlets and access holes. The design procedure that applies these equations is in §9.4 (see `ch09b_design.md`).

## Flow Assumptions and Flow Regimes

### §9.1.1 Flow type [HEC22 §9.1.1, p.137]
- **ASSUMPTION** Each segment has **steady** (discharge constant in time) and **uniform** (depth constant along the conduit) flow; average velocity is constant throughout a segment. [HEC22 §9.1.1, p.137]
- Actual flow is not steady/uniform, but peak flow at the start of each run is used, so the assumption is "conservative" design practice. [HEC22 §9.1.1, p.137]

### §9.1.2 Open channel vs. pressure flow [HEC22 §9.1.2, p.137–138]
- **Open channel design** — pipes flow partially full, free surface at atmospheric pressure, flow depth kept below conduit height. [p.137]
- **Pressure flow design** — total energy head above conduit top; HGL represents pressure head level (see §9.4). Joints must withstand pressure to avoid exfiltration; pressures are usually moderate. [p.137–138]
- **RECOMMENDED** Size storm drains on open channel flow at or below full flow for most ordinary conditions; this gives a margin of safety (larger pipe than pressure design) for inexact runoff estimates; cost savings from smaller pressure-flow pipe are typically minor. [HEC22 §9.1.2, p.138]
- **ALLOWABLE** Pressure flow design where an existing system must accommodate increased flow only under pressure; do a hydraulic and economic analysis of both methods before selecting. [HEC22 §9.1.2, p.138]
- Only parts of a system may operate under pressure at any one time; flow passes open channel -> pressure -> open channel as the hydrograph rises and falls. [p.137–138]

## Hydraulic Capacity (§9.1.3) [HEC22 §9.1.3, p.138–141]

### Equations
Manning's equation for circular pipe flowing full:

```
V = (K_V / n) · D^0.67 · S_o^0.5            [HEC22 Eq. 9.1, p.138]
Q = (K_Q / n) · D^2.67 · S_o^0.5            [HEC22 Eq. 9.2, p.138]
```
| Variable | Definition | Units (CU / SI) |
|---|---|---|
| V | Mean velocity | ft/s (m/s) |
| Q | Rate of flow | ft³/s (m³/s) |
| K_V | Unit conversion constant | **0.59** CU / **0.397** SI |
| K_Q | Unit conversion constant | **0.46** CU / **0.312** SI |
| n | Manning's roughness coefficient | dimensionless |
| D | Storm drain diameter | ft (m) |
| S_o | Slope of the energy grade line | ft/ft (m/m) |

- K_V and K_Q already combine the base Manning constant (1.486) and the circular-pipe geometry; do not mix with the 1.486 of the general open-channel form.
- Pipe diameter by inversion of Eq. 9.2: `D = [ (Q·n) / (K_Q · S_o^0.5) ]^0.375` [HEC22 Ex. 9.1, p.141].

### Table 9.1 — Manning's roughness coefficients for storm drain conduits [HEC22 Table 9.1, p.140]

| Type of Culvert | Roughness or Corrugation | Manning's n * |
|---|---|---|
| Concrete Pipe | Smooth | 0.010–0.011 |
| Concrete Boxes | Smooth | 0.012–0.015 |
| Spiral Rib Metal Pipe (printed "Spiral Rip" in manual) | Smooth | 0.012–0.013 |
| Corrugated Metal Pipe, Pipe-Arch and Box (n varies with barrel size) | 2-2/3 by 1/2 inch (annular) | 0.022–0.027 |
| | 2-2/3 by 1/2 inch (helical) | 0.011–0.023 |
| | 6 by 1 inch (helical) | 0.022–0.025 |
| | 5 by 1 inch | 0.025–0.026 |
| | 3 by 1 inch | 0.027–0.028 |
| | 6 by 2 inch (structural plate) | 0.033–0.035 |
| | 9 by 2-1/2 inch (structural plate) | 0.033–0.037 |
| Corrugated Polyethylene | Smooth | 0.009–0.015 |
| | Corrugated | 0.018–0.025 |
| Polyvinyl chloride (PVC) | Smooth | 0.009–0.011 |

*HDS-5 (FHWA 2012a) documents laboratory-derived Manning's n values. Actual field values for culverts may vary depending on the effect of abrasion, corrosion, deflection, and joint conditions.

### Table 9.2 — Increase in capacity of alternate shapes (circular pipe of the same height) [HEC22 Table 9.2, p.141]

| Shape | Area (Percent Increase) | Conveyance (Percent Increase) |
|---|---|---|
| Circular | -- | -- |
| Oval | 63 | 87 |
| Arch | 57 | 78 |
| Box (B = D) | 27 | 27 |

- **RECOMMENDED** Orient elliptical and box shapes with the longer dimension horizontal (standard practice); where horizontal clearance is limited, vertical elliptical orientation may enhance performance. Limited headroom may warrant elliptical, pipe-arch, or box shapes. [HEC22 §9.1.3, p.140]
- Check shape availability with suppliers; typically pipe-arch or elliptical is available, not both. [HEC22 §9.1.3, p.140]

### Capacity facts for circular conduits [HEC22 §9.1.3, p.138–139; Fig. 9.1, p.139]
- Peak flow capacity occurs at **93 percent** of pipe height; full-flow design is slightly conservative. [p.138–139]
- Velocity at half-full equals full-flow velocity; velocity at depths greater than half-full exceeds full-flow velocity; velocity drops off rapidly below half-full. [p.139]
- Sensitivity (Fig. 9.1): doubling D raises capacity by factor **6.35**; doubling S raises capacity by factor **1.4**; doubling n reduces capacity by **50 percent**. [p.139]
- **TYPICAL** Vendors stock 6-in increments (12, 18, 24, 30 in); 21-, 27-, 33-, 15-in sizes are listed but rarely used; a 24-in pipe usually costs less than a 21-in pipe. [HEC22 §9.1.3, p.139]

### Example 9.1 — Pipe size and capacity (method only) [HEC22 Ex. 9.1, p.141]
Given Q = 17.6 ft³/s, S_o = 0.015, n = 0.013 (concrete), 0.017 (helical CMP). Invert Eq. 9.2 for D, round up to standard size, then recompute full-flow Q and V with Eqs. 9.2 and 9.1.

| Pipe | Calculated D | Design D | Full-flow Q | Full-flow V |
|---|---|---|---|---|
| RCP (n = 0.013) | 1.69 ft (20.3 in) | 21 in | 19.3 ft³/s | 8.0 ft/s |
| Helical CMP (n = 0.017) | 1.87 ft (22.4 in) | 24 in | 21.1 ft³/s | 6.8 ft/s |

- Note: the Q and V rechecks in the manual use D = 1.75 ft for the 21-in RCP and D = 2.0 ft for the 24-in CMP. n = 0.017 corresponds to a 24-in CMP in Table 9.1. Rougher surface -> larger diameter. [p.141]

## EGL / HGL Concept (§9.1.4) [HEC22 §9.1.4, p.142–143]
- **EGL** connects total energy (elevation + pressure + velocity head). Energy at any section = energy at downstream section + losses between (friction and form/minor losses). [p.142]
- **HGL** = EGL minus velocity head: `HGL = EGL − V²/(2g)`. In open channel flow HGL is the water surface; under pressure it is the level water would rise to in an open tube and lies above the pipe crown. At just-full gravity flow HGL coincides with the pipe crown (unstable, oscillating between open channel and pressure flow). [p.142; Fig. 9.2, p.143]
- **REQUIRED (checking)** If HGL exceeds the top elevation of an inlet, access hole, or junction box, surcharging occurs and water can leave the structure; unsecured lids can be displaced ("blowout"). [p.142]
- Also evaluate the potential for flooding when a storm larger than the design storm pressurizes the system. [p.142]
- Detailed EGL/HGL procedure: §9.4 (Section 9.4 procedure; see `ch09b_design.md`). [p.142]

## Storm Drain Outfalls (§9.1.5) [HEC22 §9.1.5, p.143–144]
- HGL/EGL computations start at the **tailwater** depth/elevation at the outfall and proceed upstream. [p.143]
- Tailwater below outlet invert, or above invert but below critical depth in the outfall pipe: **no influence** on HGL. Tailwater above the pipe crown creates backwater. [p.143]
- **RECOMMENDED (starting HGL)** "In most cases, designers use the greater of the design tailwater elevation or the average of critical depth and the height of the storm drain conduit, (y_c + D)/2, as the starting point for HGL evaluation." [HEC22 §9.1.5, p.143]
- Where the outfall is a river or stream, consider joint/coincidental probability of the two hydrologic events by comparing receiving stream drainage area to storm drain area; see HEC-19 (FHWA 2022b). [p.143]
- **RECOMMENDED** Consider excessive tailwater backing up and out of inlets/access holes; flap gates at the outfall may alleviate; alternatively isolate with a pump station (Chapter 12). [p.143]
- **RECOMMENDED** Provide **energy dissipation** (riprap aprons or dissipators) where high outlet velocities are expected; design per HEC-14 (FHWA 2006a). [p.143]
- **RECOMMENDED** Orient the outfall in the **downstream direction** of the receiving channel to reduce turbulence and erosion. A perpendicular outfall can erode the opposite bank; consider bank lining (riprap or other) or an energy dissipator structure. [p.143–144]

## Energy Losses (§9.1.6) [HEC22 §9.1.6, p.144–156]
Losses occur at pipe runs (friction) and at outlets, inlets, bends, transitions, junctions, and access holes. [p.144]

### Coefficient summary (avoid mixing these)

| Coefficient | Value | Used in | Source / Page |
|---|---|---|---|
| Exit loss coefficient (outfall) | **1.0** | Eq. 9.5 | p.144 |
| K_i entrance loss (access hole, outlet control) | **0.2** | Eq. 9.15 | Kerenyi et al. 2006, p.151 |
| K_o inflow pipe exit loss (access hole) | **0.4** | Eq. 9.31 | Kerenyi et al. 2006 (see Gaps note) |
| K_ah | Table 9.4 | Eq. 9.10 (Approximate Method, preliminary only) | p.148 |

### §9.1.6.1 Friction losses [HEC22 §9.1.6.1, p.144]
```
h_f = S_f · L                                  [HEC22 Eq. 9.3, p.144]
S_f = h_f / L = [ Q·n / (K_Q · D^2.67) ]²      [HEC22 Eq. 9.4, p.144]  (full flow, circular pipe)
```
- h_f = friction loss, ft (m); S_f = friction slope, ft/ft (m/m); L = pipe length, ft (m); K_Q = 0.46 CU (0.312 SI).
- Friction slope = slope of hydraulic gradient for the run. With the steady-uniform assumption, S_f equals pipe slope for **partially full** flow. Friction is the major loss in the system. [p.144]

### §9.1.6.2 Exit losses [HEC22 §9.1.6.2, p.144–145]
```
H_o = 1.0 · [ V_o²/(2g) − V_d²/(2g) ]          [HEC22 Eq. 9.5, p.144]
```
- H_o = exit loss, ft (m); V_o = average outlet velocity, ft/s (m/s); V_d = channel velocity downstream of the outlet in the direction of pipe flow, ft/s (m/s); g = 32.2 ft/s² (9.81 m/s²).
- If V_d = 0 (e.g., reservoir) exit loss = one full velocity head. [p.145]
- Part-full flow outletting into a channel flowing in the same direction: treat exit loss as **virtually zero**. [p.145]

### §9.1.6.3 Bend losses [HEC22 §9.1.6.3, p.145]
For bends in the pipe run (not at an access hole structure), AASHTO (2014):
```
H_b = 0.0033 · Δ · V² / (2g)                   [HEC22 Eq. 9.6, p.145]
```
- H_b = bend loss, ft (m); Δ = angle of bend in **degrees**; V = pipe velocity, ft/s (m/s); g = 32.2 ft/s² (9.81 m/s²).
- The 0.0033 constant carries the degree-based form; do not enter Δ in radians.

### §9.1.6.4 Transition losses [HEC22 §9.1.6.4, p.145–146]
```
H_e = K_e · [ V_2²/(2g) − V_1²/(2g) ]          [HEC22 Eq. 9.7, p.145]  (expansion)
H_c = K_c · [ V_2²/(2g) − V_1²/(2g) ]          [HEC22 Eq. 9.8, p.146]  (contraction)
```
- K_e = expansion coefficient; K_c = contraction coefficient (no table provided); V_1 = velocity upstream of transition; V_2 = velocity downstream, ft/s (m/s); g = 32.2 ft/s² (9.81 m/s²).
- Use in open channel flow. Sign convention: the bracket is as printed (V_2² − V_1²); for an expansion V_1 > V_2 so the bracket is negative, i.e., apply as a loss magnitude.
- **RECOMMENDED** Use access holes where pipe size increases; expansions without an access hole only in rare cases. [p.145]
- **NOT PRACTICED** Contractions in storm drains: "Designers do not use contractions in storm drains because of the potential for clogging and safety hazards." [HEC22 §9.1.6.4, p.145]
- **RECOMMENDED** Ensure the maximum dimension (diameter) of conduits does **not decrease** in the downstream direction (debris/clogging and entrapment hazard). [HEC22 Debris and Clogging box, p.146]

#### Table 9.3 — Typical K_e for gradual enlargement of pipes in open channel flow [HEC22 Table 9.3, p.146]

| D_2/D_1 | 10° | 20° | 45° | 60° | 90° | 120° | 180° |
|---|---|---|---|---|---|---|---|
| 1.5 | 0.17 | 0.40 | 1.06 | 1.21 | 1.14 | 1.07 | 1.00 |
| 3 | 0.17 | 0.40 | .86 | 1.02 | 1.06 | 1.04 | 1.00 |

(Column heading: Angle of Cone; see Fig. 9.3, p.145.) Peak K_e occurs at 60° cone angle (not 180°), and the 45° / D_2/D_1 = 3 value is printed ".86" in the manual.

### §9.1.6.5 Junction losses [HEC22 §9.1.6.5, p.146–147]
Pipe junction (lateral into trunk) **without** an access hole structure; momentum-equation form:
```
H_j = [ (Q_o·V_o) − (Q_i·V_i) − (Q_l·V_l·cos θ_j) ] / [ 0.5·g·(A_o + A_i) ]  +  h_i − h_o     [HEC22 Eq. 9.9, p.146]
```
| Variable | Definition | Units |
|---|---|---|
| H_j | Junction loss | ft (m) |
| Q_o, Q_i, Q_l | Outlet, inlet (trunk), lateral flow | ft³/s (m³/s) |
| V_o, V_i, V_l | Outlet, inlet, lateral velocity | ft/s (m/s) |
| h_o, h_i | Outlet, inlet velocity head | ft (m) |
| A_o, A_i | Outlet, inlet cross-sectional area | ft² (m²) |
| θ_j | Angle between inflow trunk pipe and inflow lateral pipe (Fig. 9.4, p.147) | degrees |
| g | Gravitational acceleration | 32.2 ft/s² (9.81 m/s²) |

- **RECOMMENDED** Use junction boxes with access (access holes) wherever conduits join rather than direct pipe-to-pipe junctions, because buried junctions are debris clogging points with limited maintenance access. [HEC22 §9.1.6.5, p.146]

### §9.1.6.6 Approximate Method — inlet and access hole loss [HEC22 §9.1.6.6, p.147–148]
```
H_ah = K_ah · V_o² / (2g)                      [HEC22 Eq. 9.10, p.147]
```
- H_ah = head loss across access hole, ft (m); K_ah = head loss coefficient (Table 9.4); V_o = outlet (outflow) pipe velocity, ft/s (m/s).
- **REQUIRED restriction** Preliminary design estimate only (used to set the initial crown drop across an inlet or access hole and establish invert elevations working downstream). It **does NOT apply to EGL calculations**. [HEC22 §9.1.6.6, p.148]

#### Table 9.4 — Head loss coefficients [HEC22 Table 9.4, p.148]

| Inlet/Access Hole | Structure Configuration | K_ah | Source |
|---|---|---|---|
| Inlet | Straight run, square edge | 0.50 | FHWA (2012a) |
| Inlet | Angled through 90° | 1.50 | -- |
| Access Hole | Straight run | min ~ 0.15 | ASCE (1992) |
| Access Hole | 90° angle | 1.00 | UDFCD (2001) |
| Access Hole | 120° angle | 0.85 | UDFCD (2001) |
| Access Hole | 135° angle | 0.75 | UDFCD (2001) |
| Access Hole | 157.5° angle | 0.45 | UDFCD (2001) |

Interior angle is defined in Fig. 9.5 (p.148): angle between inflow pipe and outflow pipe through the access hole (180° = straight run).

### §9.1.6.7 FHWA Inlet and Access Hole Energy Loss [HEC22 §9.1.6.7, p.148–156]
- Improves on the Approximate Method and earlier approaches, which have limitations: a single coefficient times outlet velocity head, poor results for surcharged and supercritical systems, under-prediction of access hole depth, reliance on iteration. [p.148–149]
- The FHWA method classifies the structure by analogy to culvert inlet control and full flow; it is **direct (non-iterative)**, manually verifiable, handles surcharge, avoids supercritical-outlet-pipe problems, and performs equal or better than other methods against the FHWA laboratory dataset. [p.149]
- Three activities: (1) determine initial access hole energy level E_ai; (2) adjust for benching, inflow angle(s), and plunging flows to get E_a; (3) calculate inflow pipe exit losses and EGL_o to continue upstream. (Fig. 9.6, p.150: E_a, E_ai, E_i definitions.) [p.149]

#### Initial access hole energy level (§9.1.6.7.1) [HEC22 §9.1.6.7.1, p.150–152]

Outflow pipe energy head:
```
E_i = y + (P/γ) + V²/(2g)                      [HEC22 Eq. 9.11, p.151]
E_i = EGL_i − Z_i                              [HEC22 Eq. 9.12, p.151]
```
- E_i = outflow pipe energy head, ft (m); y = outflow pipe depth (potential head); P/γ = pressure head; V²/2g = velocity head; EGL_i = outflow pipe EGL at the access hole; Z_i = outflow pipe invert elevation.
- Use Eq. 9.12 where P cannot be assumed atmospheric. E_i serves as a check on the method.
- **REQUIRED floor** In very low flow, if computed access hole energy level is less than E_i, set the access hole energy level equal to E_i. [p.151]

Initial energy level is the **maximum** of three regimes (not a sum or average):
```
E_ai = max( E_aio, E_ais, E_aiu )              [HEC22 Eq. 9.13, p.151]
```
- E_aio = outlet control (full and partially full flow); E_ais = inlet control submerged (orifice analogy); E_aiu = inlet control unsubmerged (weir analogy), all ft (m).

Outlet control (downstream system limits discharge; outflow pipe full or partially full, subcritical):
```
E_aio = E_i + H_i                              [HEC22 Eq. 9.14, p.151]
H_i = K_i · V² / (2g)                          [HEC22 Eq. 9.15, p.151]
```
- H_i = entrance loss assuming outlet control, ft (m); **K_i = 0.2** (Kerenyi et al. 2006); V = outflow pipe velocity. (The manual's variable note for Eq. 9.14 cites "equation 9.16" for H_i; the entrance loss equation is Eq. 9.15.)

Inlet control dimensionless discharge intensity:
```
DI = Q / [ A · (g · D_o)^0.5 ]                 [HEC22 Eq. 9.16, p.152]
```
- DI = discharge intensity (dimensionless); Q = flow, ft³/s (m³/s); A = area of outflow pipe, ft² (m²); D_o = diameter of outflow pipe, ft (m); g = 32.2 ft/s² (9.81 m/s²).

```
E_ais = D_o · (DI)²                            [HEC22 Eq. 9.17, p.152]  submerged (orifice analogy)
E_aiu = 1.6 · D_o · (DI)^0.67                  [HEC22 Eq. 9.18, p.152]  unsubmerged (weir analogy)
```
- Eq. 9.17 derived from data with **DI ≤ 1.6**. Unsubmerged conditions occur in the **DI = 0.0–0.5** range (equation not limited to that range). [p.152]

#### Adjustments: benching, angled inflow, plunging inflow (§9.1.6.7.2) [HEC22 §9.1.6.7.2, p.152–156]
Superposition of additive losses is applied to E_ai (avoids extreme results when a single multiplicative coefficient is extreme):
```
E_a = E_ai + H_B + H_θ + H_P                   [HEC22 Eq. 9.19, p.152]
```
- H_B = additional loss for benching (floor configuration); H_θ = additional loss for angled inflows other than 180°; H_P = additional loss for plunging flows, all ft (m).
- E_a represents the EGL level in the access hole. **REQUIRED** If E_a < E_i, set E_a = E_i. [p.152]
- **RECOMMENDED (conservative)** Use E_a as the access hole water depth y_a for design purposes. [p.153]

**Benching**
```
H_B = C_B · (E_ai − E_i)                       [HEC22 Eq. 9.20, p.153]
```
- C_B = energy loss coefficient for benching (Table 9.5). **Negative values are intentional**: depth is reduced, not increased.
- Benching directs flow through the structure and reduces losses. Energy loss generally decreases across Fig. 9.7 configurations (a) to (e): (a) Depressed, (b) Flat, (c) Half Benching, (d) Full Benching, (e) Improved. [p.153]

#### Table 9.5 — Values for the coefficient C_B [HEC22 Table 9.5, p.154]

| Floor Configuration | Bench Submerged * | Bench Unsubmerged * |
|---|---|---|
| Flat (level) | -0.05 | -0.05 |
| Depressed | 0.0 | 0.0 |
| Half Benched | -0.05 | -0.85 |
| Full Benched | -0.25 | -0.93 |
| Improved | -0.60 | -0.98 |

*A bench submerged condition has the properties of (E_ai/D_o) > 2.5 and bench unsubmerged has (E_ai/D_o) < 1.0. **Use linear interpolation** between the two values for intermediate values. (D_o = outflow pipe diameter.)

**Angled (skewed) inflow**
```
θ_w = Σ(Q_j · θ_j) / ΣQ_j                      [HEC22 Eq. 9.21, p.154]
C_θ = 4.5 · (ΣQ_j / Q_o) · cos( θ_w / 2 )      [HEC22 Eq. 9.22, p.154]
H_θ = C_θ · (E_ai − E_i)                       [HEC22 Eq. 9.23, p.154]
```
- θ_w = flow-weighted inflow angle, degrees; Q_j = contributing flow from inflow pipe j, ft³/s (m³/s); θ_j = angle measured from the outlet pipe (**180° = straight pipe**; Fig. 9.8, p.155); Q_o = flow in outflow pipe, ft³/s (m³/s).
- **REQUIRED accounting** Summation includes **only non-plunging (hydraulically connected) inflows**; angle for each is referenced to the outlet pipe and not greater than 180°. If **all flows are plunging, set θ_w = 180°**. [p.154]
- C_θ approaches zero as θ_w approaches 180° and as relative inflow approaches zero. [p.154]

**Plunging inflow** — inflow (pipe or inlet) whose invert z_k is above the estimated structure water depth (approximated by E_ai); z_k = difference between access hole invert and inflow pipe invert elevation. Flows entering from an inlet or an elevated incoming pipe are treated as plunging. [p.152, p.154]
```
h_k = (z_k − E_ai) / D_o                       [HEC22 Eq. 9.24, p.155]
C_P = Σ(Q_k · h_k) / Q_o                       [HEC22 Eq. 9.25, p.155]
H_P = C_P · (E_ai − E_i)                       [HEC22 Eq. 9.26, p.156]
```
- h_k = relative plunge height (subscript k = plunging pipe); z_k = plunging pipe invert referenced to access hole invert, ft (m); Q_k = plunging flow, ft³/s (m³/s); C_P approaches zero as plunging proportion approaches zero.
- **REQUIRED limit** Eqs. 9.24 and 9.25 apply only where **z_k < 10·D_o**; if z_k > 10·D_o, set it to 10·D_o. [HEC22 §9.1.6.7.2, p.156]
- Plunging flows are excluded from the θ_w sum but included in the C_P sum.

**Combined adjustment** (alternative to Eq. 9.19; avoids losing small increments to rounding)
```
H_a = (C_B + C_θ + C_P) · (E_ai − E_i)         [HEC22 Eq. 9.27, p.156]
E_a = E_ai + H_a                               [HEC22 Eq. 9.28, p.156]
EGL_a = E_a + Z_a                              [HEC22 Eq. 9.29, p.156]
```
- (The manual prints the middle term of Eq. 9.27 as "C_q"; it is the angled inflow coefficient C_θ.)
- **REQUIRED** H_a must not be negative; if the result is negative, set **H_a = 0**. [p.156]
- **REQUIRED** If E_a < E_i, use the higher of the two (E_i). [p.156]
- Z_a = access hole invert, assumed equal to the outflow pipe invert Z_i. EGL_a is used as the comparison elevation for checking surcharge; water depth within the access hole is hard to determine because of turbulence and velocity head uncertainty (Kerenyi et al. 2006). [p.156]

#### Inflow pipe exit losses (§9.1.6.7.3) [HEC22 §9.1.6.7.3, p.156–157]
- Final step: compute the EGL into each inflow pipe. **Non-plunging** inflow pipes have a hydraulic connection to the water in the access hole, identified when revised access hole EGL (E_a) is greater than the inflow pipe invert elevation (Z_o). [p.156]
```
EGL_o = E_a + H_o                              [HEC22 Eq. 9.30, p.156]
H_o = K_o · V² / (2g)                          [HEC22 Eq. 9.31, p.156–157]
```
- EGL_o = inflow pipe energy grade line at the outlet end of the inflow pipe (subscript "o"), ft (m); E_a = revised access hole energy grade line, ft (m) (manual's variable list; use EGL_a, Eq. 9.29, in elevation terms); H_o = inflow pipe exit loss; V = inflow pipe velocity.
- Exit loss is computed "in the traditional manner" using the inflow pipe velocity head since supercritical flow is not a concern on the inflow pipe. [p.156]
- **K_o = 0.4** (Kerenyi et al. 2006); differs from the 1.0 coefficient of the outfall exit loss (Eq. 9.5).

## Design Criteria Summary

| Label | Criterion | Cite |
|---|---|---|
| ASSUMPTION | Steady, uniform flow per segment | [HEC22 §9.1.1, p.137] |
| RECOMMENDED | Open channel design at or below full flow; pressure flow design only for retrofits/existing capacity after hydraulic and economic analysis | [HEC22 §9.1.2, p.138] |
| FACT | Peak pipe capacity at 93% of full depth | [HEC22 §9.1.2, p.138; §9.1.3, p.139] |
| FACT | Doubling D: Q x6.35; doubling S: Q x1.4; doubling n: Q -50% | [HEC22 §9.1.3, p.139] |
| TYPICAL | 6-in pipe size increments (12, 18, 24, 30 in); avoid 15/21/27/33 in | [HEC22 §9.1.3, p.139] |
| RECOMMENDED | Starting tailwater for HGL = greater of design tailwater or (y_c + D)/2 ("in most cases") | [HEC22 §9.1.5, p.143] |
| RECOMMENDED | Energy dissipation at high-velocity outlets (HEC-14); orient outfall downstream | [HEC22 §9.1.5, p.143–144] |
| REQUIRED | Do not apply Eq. 9.10 (K_ah) to EGL calculations | [HEC22 §9.1.6.6, p.148] |
| RECOMMENDED | Access holes at pipe size increases and junctions; no contractions; diameter must not decrease downstream | [HEC22 §9.1.6.4, p.145; §9.1.6.5, p.146] |
| REQUIRED | E_ai = max of three regimes; E_a >= E_i | [HEC22 Eq. 9.13, p.151; p.152] |
| REQUIRED | H_a >= 0 (set to 0 if negative) | [HEC22 §9.1.6.7.2, p.156] |
| REQUIRED | z_k capped at 10·D_o for plunging calculations | [HEC22 §9.1.6.7.2, p.156] |
| REQUIRED | θ_w = 180° if all flows plunging | [HEC22 §9.1.6.7.2, p.154] |
| LIMIT | K_i = 0.2; K_o = 0.4 (access hole); exit loss coeff = 1.0 (outfall) | [p.151; p.156; p.144] |
| LIMIT | DI <= 1.6 (Eq. 9.17 derivation); DI 0.0–0.5 (unsubmerged regime) | [HEC22 §9.1.6.7.1, p.152] |
| LIMIT | C_B submerged: E_ai/D_o > 2.5; unsubmerged: < 1.0; linearly interpolate | [HEC22 Table 9.5, p.154] |

## Cross-Manual Notes
- **PGCo SWM §8.3.3–8.3.4** — pipe/structure design parallels; compare Manning's n against Table 9.1 and check whether SWM uses the K_ah (Approximate) approach or the FHWA method for HGL.
- **MDOT HDM Ch.5** — SHA storm drain hydraulics and HGL guidance; verify whether SHA mandates the FHWA access hole method for state projects.
- **PGCo SWM §8.2.1 / HDM §2.7** — Rational Method supplies the design Q for these equations.
- Chesapeake Bay Critical Area / NPDES / FEMA floodplain flags: tailwater and outfall design (§9.1.5) interacts with FEMA 100-year floodplain elevations and receiving stream (HEC-19) coincident flooding; outfalls to Waters of the U.S. trigger USACE/MDE permitting.

## Key Points / Notes
- **Two K constants** (K_V = 0.59, K_Q = 0.46) are not the 1.486 of the general Manning's equation; they are pre-combined for full circular pipes.
- **Three different "K" values at structures:** K_i = 0.2 (entrance, outlet control, Eq. 9.15), K_o = 0.4 (inflow pipe exit, Eq. 9.31), K_ah (Table 9.4, Approximate Method only). The outfall exit coefficient is a separate 1.0 (Eq. 9.5).
- **Table 9.3 oddity:** K_e peaks at 60° cone angle (1.21 for D_2/D_1 = 1.5), not at 180°.
- **Bend loss** Eq. 9.6 uses degrees; the pipe bend equation does not apply at access holes (use the access hole methods).
- **E_ai is a max()**, not a sum; adjustments (benching, angle, plunge) are additive (superposition), and Eq. 9.27 is preferred over Eq. 9.19 to avoid rounding loss.
- **Benching ranking (Fig. 9.7):** depressed > flat > half > full > improved in terms of decreasing energy loss.
- Sources cited by HEC-22 for this section: AASHTO (2014) bend loss; ASCE (1992), UDFCD (2001) K_ah; Kilgore (2005, 2006) and Kerenyi et al. (2006) FHWA access hole method; HDS-5 (FHWA 2012a) Manning's n; HEC-14 (FHWA 2006a) dissipators; HEC-19 (FHWA 2022b) coincident flows.

## Gaps / Verification Notes
- Eq. 9.31 and its K_o = 0.4 value appear on manual p.157 (PDF p.189). Verified from source: `H_o = K_o · V²/(2g)` with K_o = 0.4 (Kerenyi et al. 2006).
- Fig. 9.1, 9.2, 9.3, 9.5, 9.6, 9.7, 9.8 are referenced, not reproduced.
