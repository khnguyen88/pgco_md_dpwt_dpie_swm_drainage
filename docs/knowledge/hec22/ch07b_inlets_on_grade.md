# HEC22 Ch.7b — Interception Capacity of Inlets on Grade
**Source:** `docs/manuals/hif24006.pdf`
**Pages:** 91–104 (manual) · PDF pp. 123–136
**Section range:** §7.2 – §7.2.5

## Overview
§7.2 gives the equations for the flow a drainage inlet intercepts (Qi) and the flow that bypasses it (Qb) when the inlet sits on a continuous grade. Methods are given for grate inlets (frontal-flow and side-flow split with splash-over), curb-opening inlets (equivalent cross slope and required length LT), slotted inlets (same equations as curb openings), and combination inlets (equal-length and sweeper). Results feed the inlet-spacing procedure and the downstream carryover accounting in the storm drain design chapters. Gutter flow Q, spread T and velocity V come from Ch.5 (Eq. 5.2, 5.3, 5.7); sag inlets are in `ch07c_inlets_in_sags.md`. `[HEC22 §7.2, p.91]`

## General Efficiency and Bypass `[HEC22 §7.2, p.91]`

### Equation (7.1) — Inlet efficiency
```
E = Qi / Q
```
- E = inlet efficiency (fraction of gutter flow intercepted)
- Q = total gutter flow, ft3/s (m3/s)
- Qi = intercepted flow, ft3/s (m3/s)

### Equation (7.2) — Bypass (carryover) flow
```
Qb = Q - Qi
```
- Qb = bypass flow, ft3/s (m3/s); not intercepted by the inlet, routed to the next downstream inlet.

### Behavior and limits
- Interception capacity of all inlet configurations **increases** with flow rate; efficiency generally **decreases** with increasing flow rate `[HEC22 §7.2, p.91]`.
- Efficiency varies with cross slope, longitudinal slope, total gutter flow and, to a lesser extent, pavement roughness `[HEC22 §7.2, p.91]`.
- Depth of water next to the curb is the major factor in interception capacity for both grate and curb-opening inlets `[HEC22 §7.2, p.91]`.
- Grate interception depends on flow over the grate, grate size/configuration, and gutter velocity `[HEC22 §7.2, p.91]`.
- Curb-opening interception depends mainly on flow depth at the curb and opening length; local or continuous gutter depression increases depth at the curb, interception and efficiency `[HEC22 §7.2, p.91]`.
- Top-slab supports flush with the curb line can reduce effectiveness of the opening downstream of the support by as much as **50 percent**; with debris caught at the support, interception by the downstream portion may fall to near zero `[HEC22 §7.2, p.91]`. Schalla (2016) and Muhammad (2018) found no reduction from flush slab supports in the absence of debris `[HEC22 §7.2, p.91]`.
- **RECOMMENDED:** where feasible, recess intermediate top-slab supports several inches from the curb line and round their shape `[HEC22 §7.2, p.91]`.
- Slotted inlets act as side weirs like curb openings; capacity depends on flow depth, inlet length, and total gutter flow `[HEC22 §7.2, p.91]`.
- An equal-length combination inlet (grate alongside curb opening) has interception not materially different from the grate alone `[HEC22 §7.2, p.91]`.
- A sweeper combination (curb opening upstream of grate) has capacity = curb-opening length upstream of the grate + the grate; grate capacity is lowered because of the reduced spread and depth after curb-opening interception. It also intercepts debris that might clog the grate `[HEC22 §7.2, pp.91-92]`.
- For locally depressed inlets, the flow reaching the inlet depends on the **upstream** gutter section geometry, not the locally depressed geometry `[HEC22 §7.2, p.92]`.

## §7.2.1 Grate Inlets `[HEC22 §7.2.1, pp.92-96]`
- Grates are effective where clogging with debris is not a problem (see §7.1.3 for clogging) `[HEC22 §7.2.1, p.92]`.
- Approach flow is split into **frontal flow** (gutter flow over the width of the grate, reaching the front edge) and **side flow** (gutter flow beyond the grate width) `[HEC22 §7.2.1, p.92]`.
- Grates intercept all frontal flow until the **splash-over velocity** Vo is reached; above Vo frontal efficiency drops. Grates also intercept part of side flow, depending on cross slope, grate length and velocity `[HEC22 §7.2.1, p.92]`.

### Equation (7.3) — Frontal flow ratio, uniform cross slope
```
Eo = Qw / Q = 1 - (1 - W/T)^2.67
```
- Eo = frontal flow ratio
- Q = total gutter flow, ft3/s (m3/s)
- Qw = frontal flow in width W, ft3/s (m3/s)
- W = width of depressed gutter or grate, ft (m)
- T = total spread of water, ft (m)
- Applies to uniform cross slope only; composite (depressed) gutter Eo comes from Eq. 5.7 (iterative; see Examples 7.2 and 7.4).

### Equation (7.4) — Side flow ratio
```
Qs / Q = 1 - (Qw / Q) = 1 - Eo
```
- Qs = side flow, ft3/s (m3/s)

### Equation (7.5) — Frontal flow interception efficiency
```
Rf = 1 - Ku (V - Vo)
```
- Rf = ratio of frontal flow intercepted to total frontal flow
- V = velocity of flow in the gutter, ft/s (m/s) — from gutter equation (Eq. 5.3)
- Vo = gutter velocity where splash-over first occurs, ft/s (m/s) — **read from Figure 7.8 (grate-specific)**
- **Ku = 0.09 (CU); 0.295 (SI)**
- **REQUIRED:** Rf cannot exceed 1.0; if Vo > V, Rf = 1.0 (capture cannot exceed 100 percent) `[HEC22 §7.2.1, pp.92-93]`.

**Figure 7.8** (p.93) — Splash-over velocity Vo (ft/s) vs. grate length L (ft), curves for P-1-7/8, P-1-1/8, curved vane, 30-degree tilt bar, 45-degree tilt bar, P-1-7/8-4, and reticuline grates. Not reproduced. Example readings: P-1-7/8, L = 2 ft: Vo ~ 8.2 ft/s `[HEC22 §7.2.1, p.95]`; curved vane, L = 2 ft: Vo ~ 6 ft/s `[HEC22 §7.2.4, p.103]`.

### Equation (7.6) — Side flow interception efficiency
```
Rs = 1 / [ 1 + (Ku * V^1.8) / (Sx * L^2.3) ]
```
- Rs = ratio of side flow intercepted to total side flow
- V = gutter velocity, ft/s (m/s)
- Sx = pavement cross slope, ft/ft (m/m)
- L = grate length, ft (m)
- **Ku = 0.15 (CU); 0.0828 (SI)** (different from the Ku of Eq. 7.5 — do not reuse)
- Eq. 7.6 underestimates side-flow interception where velocity is low and spread only slightly exceeds grate width; error is small `[HEC22 §7.2.1, p.94]`.

### Equation (7.7) — Total grate efficiency
```
E = Rf * Eo + Rs * (1 - Eo)
```
- First term = intercepted frontal flow / total gutter flow; second term = intercepted side flow / total gutter flow. The second term is insignificant at high velocity and short grates `[HEC22 §7.2.1, p.94]`.

### Equation (7.8) — Adjusted frontal flow ratio (composite gutter, grate narrower than W)
```
E'o = Eo * (A'w / Aw)
```
- E'o = adjusted frontal flow area ratio for grates in composite cross-sections
- A'w = gutter flow area in a width equal to the grate width, ft2 (m2)
- Aw = flow area in the depressed gutter width, ft2 (m2)
- Eo for composite gutters assumes frontal flow width = depressed gutter width (= W); if grate width < W use E'o. Approximation: average velocity in the gutter applies across the entire gutter width `[HEC22 §7.2.1, p.94]`.

### Equation (7.9) — Grate interception capacity
```
Qi = E * Q = Q [ Rf * Eo + Rs * (1 - Eo) ]
```
- Substitute E'o for Eo when grate width is less than gutter width `[HEC22 §7.2.1, p.94]`.

### Example 7.1 — Grate interception on grade `[HEC22 §7.2.1, pp.94-96]`
Given (uniform section, bicycles not permitted): T = 9.84 ft (3.0 m); SL = 0.04 ft/ft; Sx = 0.025 ft/ft; W = 2 ft (0.61 m); n = 0.016. Grates: (a) P-1-7/8 2x2 ft; (b) reticuline 2x2 ft; (c) P-1-7/8 2x4 ft; (d) reticuline 2x4 ft.

| Step | Computation (P-1-7/8, 2 ft x 2 ft) | Result |
|------|------|--------|
| 1. Gutter flow (Eq. 5.2, Ku = 0.56 CU) | Q = (0.56/0.016)(0.025)^1.67 (0.04)^0.5 (9.84)^2.67 | 6.62 ft3/s |
| 2. Frontal flow ratio (Eq. 7.3) | W/T = 2.0/9.84 = 0.2; Eo = 1 - (1 - 0.2)^2.67 | 0.45 |
| 3. Gutter velocity (Eq. 5.3, Ku = 1.11 CU) | V = (1.11/0.016)(0.04)^0.5 (0.025)^0.67 (9.84)^0.67 | 5.4 ft/s |
| 4. Frontal efficiency (Eq. 7.5) | Vo ~ 8.2 ft/s (Fig. 7.8); Rf = 1 - 0.09(5.4 - 8.2) = 1.25, taken as 1.0 since Rf <= 1.0 | 1.0 |
| 5. Side flow efficiency (Eq. 7.6) | Rs = 1/[1 + (0.15)(5.4)^1.8 / ((0.025)(2.0)^2.3)] | 0.038 |
| 6. Interception (Eq. 7.9) | Qi = 6.62 [(1.0)(0.45) + (0.038)(1 - 0.45)] | 3.15 ft3/s |

Steps repeated for the other three grates.

### Table 7.4 — Interception and efficiency results for example `[HEC22 §7.2.1, p.95]`

| Grate Type and Size (width by length) | Frontal Flow Efficiency, Rf | Side Flow Efficiency, Rs | Interception, Qi (ft3/s) |
|---|---|---|---|
| P-1-7/8 (2.0 ft by 2.0 ft) | 1.0 | 0.038 | 3.15 |
| Reticuline (2.0 ft by 2.0 ft) | 0.88 | 0.038 | 2.80 |
| P-1-7/8 (2.0 ft by 4.0 ft) | 1.0 | 0.163 | 3.60 |
| Reticuline (2.0 ft by 4.0 ft) | 1.0 | 0.163 | 3.60 |

**Solution:** The P-1-7/8 parallel-bar grate (2x2) intercepts 48 percent of total flow vs. 42 percent for reticuline. Lengthening the grates is not cost-effective because the added side-flow interception is small `[HEC22 §7.2.1, p.96]`.

## §7.2.2 Curb-Opening Inlets `[HEC22 §7.2.2, pp.96-99]`
- Effective where flow depth at the curb is sufficient; less susceptible to clogging than grates, little traffic interference; perform well on flatter grades where grates would be in traffic lanes or hazardous to pedestrians/bicyclists `[HEC22 §7.2.2, p.96]`.
- Typical maximum curb-opening height is approximately **4 to 6 in** `[HEC22 §7.2.2, p.96]`.

### Equation (7.10) — Length for 100 percent interception, uniform cross slope
```
LT = Ku * Q^0.42 * SL^0.3 * [ 1 / (n * Sx) ]^0.6
```
- LT = curb-opening length required to intercept 100 percent of gutter flow, ft (m)
- Q = gutter flow, ft3/s (m3/s)
- SL = longitudinal slope, ft/ft (m/m)
- Sx = pavement cross slope, ft/ft (m/m)
- n = Manning's roughness coefficient
- **Ku = 0.6 (CU); 0.817 (SI)**

**Caveat (blue box, "Alternative On-Grade Curb Opening Design Equation"):** laboratory and CFD research indicates Eq. 7.10 **underestimates** the length needed for 100 percent interception, especially for longer inlets (>= 10 ft) (Schalla 2016, Muhammad 2018, FHWA 2022a); inlets so designed may not capture the intended flow and may allow additional bypass. **RECOMMENDED:** designers review the FHWA (2022a) technical note, which gives an alternative approach and sample computations. Eq. 7.10 remains the primary method in this manual `[HEC22 §7.2.2, p.96]`.

### Equation (7.11) — Equivalent cross slope (depressed curb opening or depressed gutter)
```
Se = Sx + S'w * Eo
```
- Se = equivalent cross slope replacing Sx in Eq. 7.10, ft/ft (m/m)
- S'w = cross slope of the gutter measured from the pavement cross slope Sx, ft/ft (m/m); **S'w = a/W = Sw - Sx** (NOT Sw itself). Convert depression a from inches to ft (1 in = 1/12 ft = 0.0833 ft)
- Eo = frontal flow ratio for the depressed section, determined by the gutter configuration upstream of the inlet
- Sw = gutter cross slope (Figure 7.9); a = gutter depression, ft; W = depression width, ft

### Equation (7.12) — LT with equivalent cross slope
```
LT = Ku * Q^0.42 * SL^0.3 * [ 1 / (n * Se) ]^0.6
```
- Same variables and Ku as Eq. 7.10 (0.6 CU; 0.817 SI). Increasing the cross slope or equivalent cross slope reduces LT; Se can be increased by a continuously depressed gutter or a locally depressed gutter `[HEC22 §7.2.2, p.97]`.

### Equation (7.13) — Efficiency of a curb opening shorter than LT
```
E = 1 - (1 - L/LT)^1.8
```
- L = curb-opening length, ft (m); applies to uniform **or** composite cross slopes `[HEC22 §7.2.2, p.97]`. Also applies to slotted inlets (§7.2.3).

**Figure 7.9** (p.97) — Depressed curb-opening inlet definition sketch: a = depression, W = depression width, Sw = depressed gutter slope, Sx = pavement cross slope. Not reproduced.

### Example 7.2 — Curb inlet on grade, undepressed (A) vs. depressed (B) `[HEC22 §7.2.2, pp.97-99]`
Given: SL = 0.01; Sx = 0.02; n = 0.016; Q = 1.77 ft3/s (0.050 m3/s); L = 9.84 ft (3.0 m); depression a = 1 in (25.4 mm); W = 2 ft (0.61 m).

| Step | Computation | Result |
|------|------|--------|
| A1. LT, no depression (Eq. 7.10) | 0.6 (1.77)^0.42 (0.01)^0.3 {1/[(0.016)(0.02)]}^0.6 | LT = 23.9 ft |
| A2. Efficiency (Eq. 7.13) | L/LT = 9.84/23.9 = 0.41; E = 1 - (1 - 0.41)^1.8 | E = 0.61 |
| A3. Interception | Qi = E Q = 0.61 x 1.77 | 1.08 ft3/s |
| B1. W/T for depressed gutter | Assume Qs = 0.64 ft3/s; Qw = 1.77 - 0.64 = 1.13; Eo = 1.13/1.77 = 0.64; Sw = Sx + a/W = 0.02 + 0.083/2.0 = 0.062; Sw/Sx = 3.1; Eq. 5.7 gives W/T = 0.24; T = 2.0/0.24 = 8.3 ft; Ts = T - W = 6.3 ft; Eq. 5.2: Qs = (0.56/0.016)(0.02)^1.67 (0.01)^0.5 (6.3)^2.67 = 0.69 ft3/s (close to assumed; no further iteration) | Eo = 0.64 |
| B2. Efficiency, depressed (Eq. 7.11-7.13) | Se = 0.02 + (0.083/2.0)(0.64) = 0.047; LT = 0.6 (1.77)^0.42 (0.01)^0.3 {1/[(0.016)(0.047)]}^0.6 = 14.3 ft; L/LT = 0.69; E = 1 - (1 - 0.69)^1.8 | E = 0.88 |
| B3. Interception | Qi = 1.77 x 0.88 | 1.56 ft3/s |

**Solution (as printed):** A) 1.08 ft3/s (0.031 m3/s); B) 1.55 ft3/s (0.044 m3/s) as stated in the solution box, an increase of approximately **40 percent** from the gutter depression `[HEC22 §7.2.2, p.99]`. (Step B3 on p.98 computes 1.56; the solution box on p.99 prints 1.55 — rounding.)

### Example 7.3 — Curb-opening length on grade `[HEC22 §7.2.2, p.99]`
Given: SL = 0.01; Sx = 0.02; n = 0.016; Q = 2.26 ft3/s (0.064 m3/s); T = 8.2 ft (2.5 m); local depression a = 2.0 in (51 mm), W = 2.0 ft (0.61 m), Eo = 0.70.
1. S'w = a/W = (2/12)/2 = 0.0833; Se = 0.02 + (0.0833)(0.7) = 0.078 (Eq. 7.11).
2. LT = 0.60 (2.26)^0.42 (0.01)^0.3 {1/[(0.016)(0.078)]}^0.6 = **11.7 ft (3.56 m)** for 100 percent interception (Eq. 7.12).

## §7.2.3 Slotted Inlets `[HEC22 §7.2.3, pp.99-100]`
- Usable on curbed or uncurbed sections; little interference with traffic. Most common problem is deposition in the pipe; configuration allows cleaning with a high-pressure water jet. Customized curb/gutter requirements and cost may favor other inlet options `[HEC22 §7.2.3, p.99]`.
- Interception is like a curb opening: a side weir with flow laterally accelerated by cross slope `[HEC22 §7.2.3, p.99]`.
- FHWA tested slot widths **>= 1.75 in** and concluded that LT for total interception is computed by **Eq. 7.10** and efficiency for a given length by **Eq. 7.13** `[HEC22 §7.2.3, pp.99-100]`.
- Overland flow: 1-, 1.75- and 2.5-in wide slotted drains captured 100 percent of approaching flow up to **0.025 ft3/s per ft** at water depths of **0.38 to 0.56 in** on slopes **0.005 to 0.09 ft/ft**; a small amount of splash-over occurred at a system capacity of 0.040 ft3/s/ft `[HEC22 §7.2.3, p.100]`.
- Figure 7.10 (p.100): slotted drain inlet at an intersection (photo; not reproduced).

## §7.2.4 Combination Inlets `[HEC22 §7.2.4, pp.100-103]`
- **Equal-length** (Figure 7.11, 45-degree tilt-bar grate alongside curb opening): interception equals the grate alone; the curb opening's benefit is capturing debris and reducing grate clogging `[HEC22 §7.2.4, p.100]`.
- **Sweeper** (Figure 7.12, curb opening extended upstream of grate): Qi = curb-opening interception upstream of grate (Qic) + grate interception (Qig) computed on the **reduced** approach flow (Q - Qic); the grate's frontal flow is reduced by the amount captured by the curb opening `[HEC22 §7.2.4, p.100]`.

### Example 7.4 — Sweeper combination inlet on grade `[HEC22 §7.2.4, pp.102-103]`
Given: SL = 0.01; Sx = 0.02; n = 0.016; a = 1 in (25.4 mm); W = 2 ft (0.61 m); Q = 1.77 ft3/s (0.050 m3/s); curb-opening length = 9.84 ft (3.0 m); curved vane grate 2 ft x 2 ft (0.61 m x 0.61 m). Grate at downstream end of curb opening.

| Step | Computation | Result |
|------|------|--------|
| 1. Curb opening upstream of grate | L = 9.84 - 2.0 | 7.84 ft |
| 2. Frontal flow ratio, depressed gutter | Assume Qs = 0.64; Qw = 1.13; Eo = 1.13/1.77 | 0.64 |
| 3. Curb-opening efficiency | Se = 0.02 + [(0.083)/(2.0)](0.64) = 0.047 (Eq. 7.11); LT = 14.3 ft (Eq. 7.12); L/LT = 7.84/14.3 = 0.55; E = 1 - (1 - 0.55)^1.8 = 0.76 (Eq. 7.13); Qic = 0.76 x 1.77 | Qic = 1.35 ft3/s |
| 4. Flow approaching grate | Qg = Q - Qic = 1.77 - 1.35 | 0.42 ft3/s |
| 5. Side flow approaching grate | Assume Qs = 0.01; Qw = 0.41; Eo = 0.41/0.42 = 0.97; Sw = 0.062; Sw/Sx = 3.1; Eq. 5.7: W/T = 0.62; T = 2.0/0.62 = 3.2 ft; Ts = 1.2 ft; Eq. 5.2: Qs = (0.56/0.016)(0.02)^1.67 (0.01)^0.5 (1.2)^2.67 = 0.01 ft3/s (matches assumed) | Eo = 0.97 |
| 6. Grate interception | A = 0.5 T^2 Sx + 0.5 a W = 0.5(3.2)^2(0.02) + 0.5(0.083)(2.0) = 0.185 ft2; V = 0.42/0.185 = 2.27 ft/s; Vo = 6 ft/s (Fig. 7.8); Rf = 1 - 0.09(2.27 - 6.0) > 1.0, so Rf = 1.0 (Eq. 7.5); Rs = 1/(1 + [(0.15)(2.27)^1.8]/[(0.02)(2.0)^2.3]) = 0.13 (Eq. 7.6); Qig = 0.42[(1.0)(0.97) + (0.13)(1 - 0.97)] (Eq. 7.9) | Qig = 0.41 ft3/s |
| 7. Total (curb opening adjacent to grate neglected) | Qi = Qic + Qig = 1.35 + 0.41 | 1.76 ft3/s |

**Solution:** Intercepts 1.76 ft3/s (0.536 m3/s), nearly 100 percent of the 1.77 ft3/s (0.539 m3/s) approaching `[HEC22 §7.2.4, p.103]`.

## §7.2.5 Comparison of Interception Capacity of Inlets on Grade `[HEC22 §7.2.5, pp.103-104]`
Qualitative guidance from **Figure 7.13** (p.104; curves not reproduced): gutter flow held at 3.2 ft3/s (0.09 m3/s), cross slope 3 percent (Sx = 0.03), n = 0.016, varying SL. (Figure 7.14, p.105, repeats the comparison at SL = 6 percent, Sx = 0.03, n = 0.016 over a range of flows; splash-over on a reticuline grate begins at about 0.7 ft3/s at 6 percent slope — continues on p.105, outside this range.)

Curve key for Figure 7.13 `[HEC22 §7.2.5, p.104]`:
- Grates (L = 4 ft, W = 2 ft): A. P-1-7/8
- Grates (L = 2 ft, W = 2 ft): 1. P-1-7/8 (1A in plot); 1B. P-1-1/8; 2. curved vane; 3. 45-degree inclined bar; 4. P-1-7/8-4; 5. 30-degree inclined bar; 6. reticuline
- Slotted inlets (W >= 1.75 in) and curb openings (h >= 4.25 in): 7. L = 20 ft; 8. L = 15 ft; 9. L = 10 ft; 10. L = 5 ft
- Depressed curb openings (W = 2 ft, a = 2 in): 11. L = 10 ft; 12. L = 5 ft

Findings:
- Slotted and curb-opening inlets lose interception capacity and efficiency as SL increases (curb depth decreases with velocity). Increasing cross slope, gutter depression, or local depression increases interception; depressed openings capture significantly more than undepressed openings of the same length (curves 11-12 vs. 9-10) `[HEC22 §7.2.5, pp.103-104]`.
- Grate interception increases with SL until splash-over velocity is reached, then decreases. P-1-7/8 grates (curves 1, 1A) keep increasing over the plotted slopes because gutter velocity has not reached their Vo `[HEC22 §7.2.5, p.104]`.
- Parallel-bar and curved-vane grates are relatively efficient at higher velocities; reticuline is least efficient. At low velocities all grates perform about equally, but some (e.g., reticuline) are more prone to debris clogging than parallel-bar grates `[HEC22 §7.2.5, p.104]`.
- Length increases interception: the 4-ft grate (A) intercepts more than the 2-ft grate (1A), but doubling length gives only a modest gain because side flow, not frontal flow, is escaping; wider grates could help. Lengthening curb openings and slotted inlets is more beneficial (10 ft curves 9 and 11 vs. 5 ft curves 10 and 12) `[HEC22 §7.2.5, p.104]`.

## Design Procedure
**Grate on grade (uniform cross slope)**
1. Compute gutter flow Q, spread T (Eq. 5.2 / Ch.5) and velocity V (Eq. 5.3).
2. Eo = 1 - (1 - W/T)^2.67 (Eq. 7.3); use Eq. 5.7 and E'o (Eq. 7.8) for composite gutters.
3. Vo from Figure 7.8 for grate type and length; Rf = 1 - Ku(V - Vo) (Eq. 7.5), cap at 1.0.
4. Rs from Eq. 7.6.
5. Qi = Q[Rf Eo + Rs(1 - Eo)] (Eq. 7.9); Qb = Q - Qi (Eq. 7.2).

**Curb opening / slotted inlet on grade**
1. Determine Q, SL, Sx, n; if depressed, compute Eo (Eq. 5.7, iterating Qs) and Se = Sx + (a/W)Eo (Eq. 7.11).
2. LT from Eq. 7.10 (uniform) or Eq. 7.12 (depressed); consider FHWA 2022a for L >= 10 ft.
3. If L >= LT, E = 1.0; otherwise E = 1 - (1 - L/LT)^1.8 (Eq. 7.13).
4. Qi = E Q; Qb = Q - Qi.

**Sweeper combination**
1. Curb-opening length upstream of grate = total length - grate length.
2. Compute Qic via curb-opening procedure on that length.
3. Qg = Q - Qic; recompute spread, Eo, area and velocity for Qg; compute Qig by grate procedure.
4. Qi = Qic + Qig (adjacent curb opening beside grate neglected).

## Key Points / Notes
- Frontal-flow Eo (Eq. 7.3) is for **uniform** cross slope; composite gutters use Eq. 5.7 (iterative on Qs) — Example 7.2 step B1 refers to Example 5.2(B).
- Use S'w = a/W (= Sw - Sx) in Eq. 7.11, not Sw.
- Eq. 7.5 and Eq. 7.6 have different Ku values (0.09/0.295 vs. 0.15/0.0828). Eq. 5.2 uses Ku = 0.56 (CU) and Eq. 5.3 uses Ku = 1.11 (CU) in the examples.
- Vo is grate-specific; always read from Figure 7.8 with grate length.
- In a sweeper combination, the grate uses the reduced approach flow (Q - Qic).
- Clogging of grates: see §7.1.3 (`ch07a_inlet_types.md`); sweeper and combination configurations reduce debris clogging.
- Cross-manual: PGCo SWM Ch.8 storm drain design — bypass flow Qb is carried to the next downstream inlet; MDOT SHA HDM Ch.5 pavement drainage adopts the same FHWA interception equations; Rational Method inflow to each inlet per HEC-22 Ch.4 = SWM §8.2.1 = HDM §2.7.

## Cross-References
- Internal HEC-22: §5.1-5.3 (gutter flow Eq. 5.2, 5.3, 5.7; Example 5.2(B)) in `ch05_pavement_drainage.md`; §7.1 inlet types/clogging in `ch07a_inlet_types.md`; §7.3 sag inlets in `ch07c_inlets_in_sags.md`; §7.4-7.5 location/spacing in `ch07d_inlet_location_median.md`
- SWM Ch.8; MDOT HDM Ch.5
