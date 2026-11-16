# Spec — HEC-22 Ch.9 §9.1.1–9.1.6.5 Hydraulics (Part 1 of ch09a)

**PDF pages:** 169–178 | **HEC22 manual pages:** 137–146
**Output file:** `docs/knowledge/hec22/ch09a_hydraulics.md` (first half)

---

## Scope
Flow type assumptions, open channel vs. pressure flow, hydraulic capacity (Manning's for storm drains), EGL/HGL concept, storm drain outfalls/tailwater, and first five energy loss components (friction, exit, bend, transition/expansion-contraction, junction losses — not access hole, which is Part 2).

## Section List
1. §9.1 Hydraulics of Storm Drainage Systems overview — p.137
2. §9.1.1 Flow Type Assumptions (steady uniform) — p.137
3. §9.1.2 Open Channel and Pressure Flow — p.137–138
4. §9.1.3 Hydraulic Capacity (Manning's; Tables 9.1 & 9.2; Example 9.1) — p.138–141
5. §9.1.4 Energy Grade Line / Hydraulic Grade Line — p.142
6. §9.1.5 Storm Drain Outfalls (tailwater, energy dissipation, orientation) — p.143–144
7. §9.1.6 Energy Losses intro — p.144
   - §9.1.6.1 Pipe Friction Losses — p.144
   - §9.1.6.2 Exit Losses — p.144–145
   - §9.1.6.3 Bend Losses — p.145
   - §9.1.6.4 Transition Losses (expansion, contraction) — p.145–146
   - §9.1.6.5 Junction Losses — p.146

## Equations Checklist (every eq. with number, variables, units)

### Eq. 9.1 — Velocity, circular pipe flowing full (Manning's) — p.138
```
V = (K_V / n) · D^0.67 · S_o^0.5
```
- V = mean velocity, ft/s (m/s)
- K_V = unit conversion constant = **0.59** CU (**0.397** SI)
- n = Manning's roughness coefficient (dimensionless)
- D = storm drain diameter, ft (m)
- S_o = slope of the energy grade line, ft/ft (m/m)

### Eq. 9.2 — Discharge, circular pipe flowing full (Manning's) — p.138
```
Q = (K_Q / n) · D^2.67 · S_o^0.5
```
- Q = rate of flow, ft³/s (m³/s)
- K_Q = unit conversion constant = **0.46** CU (**0.312** SI)
- Other variables per Eq. 9.1.

### Eq. 9.3 — Friction head loss — p.144
```
h_f = S_f · L
```
- h_f = friction loss, ft (m)
- S_f = friction slope, ft/ft (m/m)
- L = length of pipe, ft (m)

### Eq. 9.4 — Friction slope (full-flow circular) — p.144
```
S_f = (h_f / L) = [ Q·n / (K_Q · D^2.67) ]²
```
- K_Q = 0.46 CU (0.312 SI)
- For partially full flow with steady uniform assumption, S_f = pipe slope.

### Eq. 9.5 — Exit loss (sudden expansion / endwall) — p.144
```
H_o = 1.0 · [ V_o² / (2g)  −  V_d² / (2g) ]
```
- V_o = average outlet velocity, ft/s (m/s)
- V_d = channel velocity downstream of outlet in direction of pipe flow, ft/s (m/s)
- g = gravitational acceleration = **32.2 ft/s² (9.81 m/s²)**
- Notes: if V_d = 0 (reservoir), exit loss = one velocity head. For part-full flow into co-flowing channel, exit loss ≈ 0. Capture both notes.

### Eq. 9.6 — Bend loss (pipe bend, not at access hole) — p.145
```
H_b = 0.0033 · Δ · V² / (2g)
```
- Δ = angle of bend, **degrees**
- V = pipe velocity, ft/s (m/s)
- Source: AASHTO 2014.

### Eq. 9.7 — Expansion transition loss (open-channel) — p.145
```
H_e = K_e · [ V_2² / (2g)  −  V_1² / (2g) ]
```
- K_e = expansion coefficient (dimensionless) — see Table 9.3
- V_1 = velocity upstream of transition, ft/s (m/s)
- V_2 = velocity downstream of transition, ft/s (m/s)

### Eq. 9.8 — Contraction transition loss — p.146
```
H_c = K_c · [ V_2² / (2g)  −  V_1² / (2g) ]
```
- K_c = contraction coefficient (dimensionless)
- Note: HEC-22 advises designers **not** to use contractions in storm drains (clogging, safety). Capture this prohibition.

### Eq. 9.9 — Junction loss (pipe junction without access hole) — p.146
```
H_j = [ (Q_o V_o) − (Q_i V_i) − (Q_l V_l cos θ_j) ] / [ 0.5·g·(A_o + A_i) ]  +  h_i − h_o
```
- H_j = junction loss, ft (m)
- Q_o, Q_i, Q_l = outlet, inlet (trunk), lateral flow, ft³/s (m³/s)
- V_o, V_i, V_l = outlet, inlet, lateral velocity, ft/s (m/s)
- h_i, h_o = inlet and outlet velocity head, ft (m)
- A_o, A_i = outlet and inlet cross-sectional area, ft² (m²)
- θ_j = angle between inflow trunk pipe and inflow lateral pipe (see Figure 9.4)

## Tables (verbatim)

### Table 9.1 — Manning's n for Storm Drain Conduits — p.140
Reproduce full table verbatim. Rows: Concrete Pipe (smooth, 0.010–0.011); Concrete Boxes (smooth, 0.012–0.015); Spiral Rib Metal Pipe (smooth, 0.012–0.013); Corrugated Metal Pipe, Pipe-Arch and Box (varies by corrugation — 2-2/3×1/2 annular 0.022–0.027; 2-2/3×1/2 helical 0.011–0.023; 6×1 helical 0.022–0.025; 5×1 0.025–0.026; 3×1 0.027–0.028; 6×2 structural plate 0.033–0.035; 9×2-1/2 structural plate 0.033–0.037); Corrugated Polyethylene (smooth 0.009–0.015; corrugated 0.018–0.025); PVC (smooth 0.009–0.011). Include footnote: HDS-5 (FHWA 2012a) laboratory values; field may vary with abrasion/corrosion/deflection/joints.

### Table 9.2 — Capacity Increase for Alternate Shapes (same height as circular) — p.141
| Shape | Area (% Increase) | Conveyance (% Increase) |
|---|---|---|
| Circular | -- | -- |
| Oval | 63 | 87 |
| Arch | 57 | 78 |
| Box (B = D) | 27 | 27 |

### Table 9.3 — K_e for Gradual Enlargement (Open Channel) — p.146
| D_2/D_1 | 10° | 20° | 45° | 60° | 90° | 120° | 180° |
|---|---|---|---|---|---|---|---|
| 1.5 | 0.17 | 0.40 | 1.06 | 1.21 | 1.14 | 1.07 | 1.00 |
| 3   | 0.17 | 0.40 | 0.86 | 1.02 | 1.06 | 1.04 | 1.00 |

## Numeric Limits / Criteria Checklist

- **ASSUMPTION** Design procedures assume **steady, uniform flow** per segment. [p.137]
- **DESIGN PHILOSOPHY** Open channel design preferred; margin of safety. Pressure flow allowed for retrofits with existing capacity. [p.138]
- **FACT** Peak full-flow capacity of a circular pipe actually occurs at **93% of full depth**; designing for full flow is conservative. [p.138, p.139]
- **FACT** Velocity at half-full equals velocity at full flow (circular). [p.139]
- **FACT** Velocity drops off rapidly below half-full depth; velocities above half-full exceed full-flow velocity. [p.139]
- **RECOMMENDED** Use **tangent (straight) runs** between access holes; use benching to reduce access hole losses. [cross-ref §8.2.1]
- **FACT** Capacity sensitivity (Figure 9.1): doubling D increases Q by ×6.35; doubling S increases Q by ×1.4; doubling n reduces Q by 50%. [p.139]
- **TYPICAL** Pipe sizes come in 6-in increments (12, 18, 24, 30…); 3-in increments (15, 21, 27, 33) often more expensive. [p.139]
- **PROHIBITED (design practice)** Contractions in storm drains — "Designers do not use contractions in storm drains because of the potential for clogging and safety hazards." [p.145]
- **RECOMMENDED** Use junction boxes (access holes) at pipe junctions rather than direct pipe-to-pipe junctions (clogging/maintenance). [p.146]
- **TAILWATER STARTING ELEVATION** for HGL: use greater of design tailwater or **(y_c + D)/2** (average of critical depth and height). [p.143]
- **ENERGY DISSIPATION** required where high velocities at outlet; reference HEC-14 (FHWA 2006a) for dissipator design. [p.143]
- **ORIENTATION** Orient outfall in downstream direction of receiving stream to reduce turbulence/scour. [p.143–144]

## Figures to Reference
- Figure 9.1 Storm drain capacity sensitivity — p.139
- Figure 9.2 EGL and HGL in pipe flow (open channel vs. pressure) — p.143
- Figure 9.3 Angle of cone for pipe diameter changes — p.145
- Figure 9.4 Interior angle definition for pipe junctions — p.147 (defines θ_j for Eq. 9.9; sits at start of Part 2 page)

## Worked Example to Reference
- **Example 9.1** Pipe size alternative and capacity (p.141): RCP vs. helical CMP, Q = 17.6 cfs, S_o = 0.015, n = 0.013 / 0.017. Demonstrates Eq. 9.2 inversion to D = [(Q·n)/(K_Q·S_o^0.5)]^0.375. Summarize result (D_RCP = 21 in, D_CMP = 24 in; full-flow Q = 19.3 vs 21.1 cfs; V = 8.0 vs 6.8 ft/s). Do not transcribe every step; cite method.

## Tricky Points
- Two K constants: K_V = 0.59, K_Q = 0.46 in CU (both differ from 1.486 you see in the base Manning's equation; these are already combined for circular pipes). Define clearly to avoid confusion.
- Eq. 9.5 exit loss coefficient = 1.0 (not variable); the K_o = 0.4 appears later for inflow pipe exit in access hole method (Eq. 9.31). Distinguish.
- Bend loss Eq. 9.6 has Δ in **degrees** (not radians). The 0.0033 constant hides a degree-to-radian conversion.
- Expansion/contraction equations (9.7, 9.8) use **(V_2² − V_1²)**; if V_1 > V_2 (expansion), the term is negative — K_e·|ΔKE| convention assumed.
- Table 9.3: largest K_e at 60°–90° cone angle (not 180°) — counterintuitive; flag.
- Junction loss Eq. 9.9 is a momentum-equation form; different from the simpler K·V²/2g approach used for access holes.
- Pressure flow design sometimes called for retrofits only; new designs typically open-channel.

## Cross-Manual Notes
- **PGCo SWM §8.3.3–8.3.4** — pipe hydraulics using Manning's; compare n-values with Table 9.1.
- **MDOT HDM Ch.5** — SHA storm drain hydraulics, likely uses same Manning's approach; cross-reference n-table.
- SWM Rational Method §8.2.1 for Q input.

## Word Target
~1500–1800 words for this part (equation-heavy).
