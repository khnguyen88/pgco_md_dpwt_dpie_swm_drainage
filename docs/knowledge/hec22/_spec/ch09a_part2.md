# Spec — HEC-22 Ch.9 §9.1.6.6–9.1.6.7 Access Hole Energy Losses (Part 2 of ch09a)

**PDF pages:** 179–188 | **HEC22 manual pages:** 147–156
**Output file:** `docs/knowledge/hec22/ch09a_hydraulics.md` (second half)

---

## Scope
Access hole energy loss methods — the heart of HGL/EGL computation at manholes/inlets. Two methods:
- **§9.1.6.6 Approximate Method** (K_ah·V²/2g; preliminary estimates only; Table 9.4).
- **§9.1.6.7 FHWA Method** (comprehensive, direct/non-iterative) — covers initial energy level E_ai from inlet/outlet control, adjustments for benching, angled inflow, plunging inflow; final exit losses.

## Section List
1. §9.1.6.6 Approximate Method for Inlet and Access Hole Energy Loss — p.147–148
2. §9.1.6.7 FHWA Inlet and Access Hole Energy Loss — p.148–156
   - §9.1.6.7.1 Determining Initial Access Hole Energy Level — p.150–152
   - §9.1.6.7.2 Adjusting for Benching, Angled Inflow, and Plunging Inflow — p.152–155
   - §9.1.6.7.3 Calculating Inflow Pipe Exit Losses — p.155–156 (ends p.156 w/ Eq. 9.31)

## Equations Checklist

### Eq. 9.10 — Approximate access hole loss — p.147
```
H_ah = K_ah · V_o² / (2g)
```
- H_ah = head loss across access hole, ft (m)
- K_ah = head loss coefficient (dimensionless, from Table 9.4)
- V_o = outlet pipe velocity, ft/s (m/s)
- **Does not apply to EGL calculations** — preliminary crown drop only. Capture this restriction.

### Eq. 9.11 — Outflow pipe energy head components — p.151
```
E_i = y + (P/γ) + V²/(2g)
```
- E_i = outflow pipe energy head, ft (m)
- y = outflow pipe depth (potential head), ft (m)
- P/γ = outflow pipe pressure head, ft (m)
- V²/2g = outflow pipe velocity head, ft (m)

### Eq. 9.12 — Energy head as EGL minus invert — p.151
```
E_i = EGL_i − Z_i
```
- EGL_i = outflow pipe EGL at access hole
- Z_i = outflow pipe invert elevation

### Eq. 9.13 — Initial access hole energy level (maximum of three) — p.151
```
E_ai = max( E_aio, E_ais, E_aiu )
```
- E_aio = outlet control (full + partially full) estimate
- E_ais = inlet control submerged (orifice analogy) estimate
- E_aiu = inlet control unsubmerged (weir analogy) estimate

### Eq. 9.14 — Outlet control initial energy — p.151
```
E_aio = E_i + H_i
```

### Eq. 9.15 — Outlet-control entrance loss — p.151
```
H_i = K_i · V²/(2g)
```
- K_i = **0.2** (Kerenyi et al. 2006). Capture coefficient value.

### Eq. 9.16 — Discharge intensity (dimensionless) — p.152
```
DI = Q / [ A · (g · D_o)^0.5 ]
```
- A = area of outflow pipe, ft² (m²)
- D_o = diameter of outflow pipe, ft (m)
- Submerged equation (Eq. 9.17) derived for DI ≤ 1.6; unsubmerged (Eq. 9.18) for DI 0.0–0.5 range (not limited to range).

### Eq. 9.17 — Submerged inlet control (orifice analogy) — p.152
```
E_ais = D_o · (DI)²
```

### Eq. 9.18 — Unsubmerged inlet control (weir analogy) — p.152
```
E_aiu = 1.6 · D_o · (DI)^0.67
```

### Eq. 9.19 — Revised access hole energy level — p.152
```
E_a = E_ai + H_B + H_θ + H_P
```
- H_B = additional loss for benching
- H_θ = additional loss for angled inflow (not 180°)
- H_P = additional loss for plunging inflow

### Eq. 9.20 — Benching loss — p.153
```
H_B = C_B · (E_ai − E_i)
```
- C_B = benching coefficient (Table 9.5; **negative values** mean depth is reduced).

### Eq. 9.21 — Flow-weighted angled inflow — p.154
```
θ_w = Σ(Q_j · θ_j) / Σ Q_j
```
- θ_j = angle measured from outlet pipe (180° is straight pipe)
- Only non-plunging flows included; if all plunging, set θ_w = 180°.

### Eq. 9.22 — Angled inflow coefficient — p.154
```
C_θ = 4.5 · (Σ Q_j / Q_o) · cos(θ_w / 2)
```

### Eq. 9.23 — Angled inflow loss — p.154
```
H_θ = C_θ · (E_ai − E_i)
```

### Eq. 9.24 — Relative plunge height — p.155
```
h_k = (z_k − E_ai) / D_o
```
- z_k = plunging pipe invert elevation referenced to access hole invert
- **Valid only for z_k < 10·D_o**; if z_k > 10·D_o, set to 10·D_o.

### Eq. 9.25 — Plunging flow coefficient — p.155
```
C_P = Σ(Q_k · h_k) / Q_o
```

### Eq. 9.26 — Plunging inflow loss — p.156
```
H_P = C_P · (E_ai − E_i)
```

### Eq. 9.27 — Combined additional loss (alternative to Eq. 9.19) — p.156
```
H_a = (C_B + C_θ + C_P) · (E_ai − E_i)
```
- If result negative, **set H_a = 0**. Capture rule.

### Eq. 9.28 — Revised access hole energy — p.156
```
E_a = E_ai + H_a
```
- If E_a < E_i, use E_i for E_a.

### Eq. 9.29 — Access hole EGL — p.156
```
EGL_a = E_a + Z_a
```
- Assumes access hole invert Z_a = outflow pipe invert Z_i.

### Eq. 9.30 — Non-plunging inflow pipe energy head — p.156
```
EGL_o = E_a + H_o
```

### Eq. 9.31 — Inflow pipe exit loss — p.156 (continues on p.157 physically, logically ends Part 2)
```
H_o = K_o · V²/(2g)
```
- K_o = **0.4** (Kerenyi et al. 2006). Capture value.
- Note: this K_o differs from the 1.0 of Eq. 9.5 outfall exit loss.

## Tables (verbatim)

### Table 9.4 — Head loss coefficients K_ah (Approximate Method) — p.148

| Inlet/Access Hole | Structure Configuration | K_ah | Source |
|---|---|---|---|
| **Inlet** | Straight run, square edge | 0.50 | FHWA (2012a) |
| **Inlet** | Angled through 90° | 1.50 | — |
| **Access Hole** | Straight run | min ~ 0.15 | ASCE (1992) |
| **Access Hole** | 90° angle | 1.00 | UDFCD (2001) |
| **Access Hole** | 120° angle | 0.85 | UDFCD (2001) |
| **Access Hole** | 135° angle | 0.75 | UDFCD (2001) |
| **Access Hole** | 157.5° angle | 0.45 | UDFCD (2001) |

### Table 9.5 — Benching Coefficient C_B — p.154

| Floor Configuration | Bench Submerged* | Bench Unsubmerged* |
|---|---|---|
| Flat (level) | −0.05 | −0.05 |
| Depressed | 0.00 | 0.00 |
| Half Benched | −0.05 | −0.85 |
| Full Benched | −0.25 | −0.93 |
| Improved | −0.60 | −0.98 |

*Bench submerged: (E_ai/D_o) > 2.5; bench unsubmerged: (E_ai/D_o) < 1.0. Use **linear interpolation** between. Capture definitions.

## Figures to Reference
- Figure 9.5 Interior angle for access holes — p.148
- Figure 9.6 Access hole energy level definitions (E_a, E_ai, E_i) — p.150
- Figure 9.7 Access hole benching methods (depressed, flat, half, full, improved) — p.153
- Figure 9.8 Access hole angled inflow definition (θ_j for Q_j) — p.155

## Numeric Limits / Criteria Checklist
- **RESTRICTION** Approximate Method (Eq. 9.10) for **preliminary design only**; **does NOT apply to EGL calculations**. [p.148]
- **FHWA Method** direct (non-iterative), manually verifiable; reflects inlet-control / full-flow culvert analogy. [p.149]
- **E_a floor:** If computed E_a < outflow pipe energy head E_i, set E_a = E_i. [p.152, p.156]
- **H_a non-negative:** Eq. 9.27 result must be ≥ 0; set to 0 if negative. [p.156]
- **C_B linear interpolation** between submerged (ratio > 2.5) and unsubmerged (< 1.0). [p.154 footnote]
- **θ_w = 180°** if all flows plunging. [p.154]
- **Plunging valid for z_k < 10·D_o;** cap at 10·D_o. [p.155]
- **K_i = 0.2** (outlet-control entrance loss). [p.151]
- **K_o = 0.4** (inflow pipe exit loss within access hole method). [p.156]
- **DI range** — submerged (Eq. 9.17) derived up to DI ≤ 1.6; unsubmerged (Eq. 9.18) 0.0–0.5. [p.152]

## Tricky Points
- **Two "exit loss" coefficients:** K_o = 1.0 (outfall, Eq. 9.5) vs K_o = 0.4 (inflow pipe exit, Eq. 9.31). Executing agents must distinguish clearly or reuse of K_o will produce bugs.
- **Three K values at access hole:** K_i = 0.2 entrance (outlet control, Eq. 9.15), K_o = 0.4 exit for inflow (Eq. 9.31), K_ah from Table 9.4 for approximate method only. Call out explicitly.
- **C_B negative values are intentional** — benching reduces energy loss (depth decreases). Not an error.
- Figure 9.7 configuration order (a→e) correlates with decreasing energy loss: depressed > flat > half > full > improved. Capture this ordering note.
- E_ai = **max** of three regimes (Eq. 9.13) — not sum, not average. Common error.
- Plunging flows **are excluded** from θ_w summation but **included** in C_P summation. Separate flow accounting.
- E_a can be reached via two paths: superposition (Eq. 9.19) or combined coefficient (Eq. 9.27). Mathematically equivalent per text; Eq. 9.27 preferred to avoid rounding loss.
- **Water depth y_a** in access hole: text advises using E_a conservatively for y_a (depth hard to determine).
- **E_ai/D_o ratio** governs benching regime; this is the energy level divided by **outflow pipe** diameter.

## Cross-Manual Notes
- **PGCo SWM §8.3.3–8.3.4** — likely uses older AASHTO method or K_ah approach; FHWA method is newer.
- **MDOT HDM Ch.5** — SHA may mandate FHWA method for state projects; verify.
- HEC-22 FHWA method references Kilgore 2005/2006 and Kerenyi 2006; AASHTO 2014 still cited for pipe-only bend losses.
- Approximate Method's crown drop calc is used in preliminary design (Ch.9.3 Step 3) — not final.

## Word Target
~1800–2200 words (equation-heavy; 22 equations here or shared across §9.1.6.6–7).
