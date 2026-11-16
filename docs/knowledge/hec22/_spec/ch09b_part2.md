# Spec — HEC-22 Ch.9 §9.4 HGL/EGL Evaluation Procedure (Part 2 of ch09b)

**PDF pages:** 195–209 | **HEC22 manual pages:** 163–177
**Output file:** `docs/knowledge/hec22/ch09b_design.md` (second half)

---

## Scope
§9.4 Hydraulic and Energy Grade Line Evaluation — Steps 4 through 9 of the storm drain design procedure. Procedure proceeds **upstream from outfall**, applying tailwater as starting condition and summing pipe + structure losses. Covers downstream-end case classification (Table 9.6) and upstream-end flow condition identification (Table 9.7). Worked **Example 9.2** on p.165–177 demonstrates the full procedure including full method of §9.1.6.7.

## Section List
1. §9.4 HGL/EGL Evaluation (intro + Figure 9.9) — p.163
2. Step 4 — Tailwater at outfall — p.163
3. Step 5 — HGL/EGL at downstream end of each pipe (Table 9.6 cases A–E) — p.164
4. Step 6 — HGL/EGL at upstream end of each pipe (Table 9.7 conditions A–D) — p.164
5. Step 7 — EGL/HGL in a structure (apply §9.1.6.6 or §9.1.6.7) — p.165
6. Step 8 — Repeat Steps 5–7 upstream for all pipes/structures — p.165
7. Step 9 — Examine results (surface vs. EGL check) — p.165
8. Example 9.2 — Storm drain design worked example — p.165–177

## Equations Checklist
No new numbered equations in §9.4 — procedure reuses Eqs. 9.1–9.31 established in Part 1/Part 2 of ch09a, plus Eq. 9.32 (Ch.9b part 1).

## Tables (verbatim)

### Table 9.6 — Case conditions and downstream EGL estimates — p.164

| Case | Situation | EGL_o Estimate |
|---|---|---|
| A | EGL_a ≥ TOC_o (submerged) | EGL_a + exit loss |
| B | TOC_o ≥ EGL_a > BOC_o + y_n | BOC_o + velocity head + exit loss |
| C | BOC_o + y_n ≥ EGL_a > BOC_o + y_c | BOC_o + max(EGL_a + exit loss OR normal depth + velocity head) |
| D | BOC_o + y_c ≥ EGL_a > BOC_o | BOC_o + normal depth + velocity head |
| E | BOC_o ≥ EGL_a (plunging pipe) | BOC_o + normal depth + velocity head |

Note: All cases apply for mildly sloped pipes. Cases A and E also apply to steep pipes. Define:
- EGL_a = EGL in access hole
- TOC_o = top-of-crown of outflow pipe (= BOC_o + D)
- BOC_o = bottom-of-crown (invert) of outflow pipe
- y_n = normal depth; y_c = critical depth

### Table 9.7 — Flow conditions at upstream end of conduit — p.164

| Condition | Situation | Flow Condition |
|---|---|---|
| A | HGL_i ≥ TOC_i | Full flow (surcharge) |
| B | TOC_i ≥ HGL_i > BOC_i + y_n **AND** TOC_i ≥ HGL_i > BOC_i + y_c | Conduit not full; downstream-controlled |
| C | BOC_i + y_n ≥ HGL_i > BOC_i + y_c | Subcritical partial flow |
| D | BOC_i + y_c ≥ HGL_i | Supercritical partial flow |

For Cases A, B, C — compute HGL/EGL via pipe friction + minor losses. For Case D (supercritical) — losses **not carried upstream**; use velocity head at normal depth + HGL at normal depth.

## Procedure Checklist (Steps 4–9)

### Step 4 — Tailwater at outfall — p.163
- Estimate water surface at discharge point (pond/lake/receiving stream/pipe outlet).
- **If receiving water < pipe invert:** tailwater has no influence on HGL.
- **If receiving water < critical depth in outfall pipe:** tailwater has no influence.
- **Otherwise:** use greater of (design tailwater) or (y_c + D)/2 as HGL starting point.
- Can involve coincident flow analysis, tidal routing, detention routing. Reference HEC-19 (FHWA 2022b) for coincident flows.

### Step 5 — Downstream end HGL/EGL — p.164
- Starting with outfall pipe, use tailwater as EGL_a for Case A test; subsequent pipes use upstream structure's EGL.
- Apply Table 9.6 to classify and compute EGL_o (downstream end of pipe, just inside).

### Step 6 — Upstream end HGL/EGL — p.164
- Compute HGL at upstream end (depth + invert elevation).
- Apply Table 9.7 to identify flow condition.
- For Conditions A, B, C: EGL_i = EGL_o + pipe friction loss (Eq. 9.3–9.4) + any minor pipe losses (bend Eq. 9.6, transition Eq. 9.7).
- For Condition D (supercritical): recompute HGL_i = BOC_i + y_n; EGL_i = HGL_i + V²/2g at normal depth. Prior pipe's losses not propagated.

### Step 7 — EGL/HGL in Structure — p.165
- **Preferred:** apply **§9.1.6.7 FHWA method** (Eqs. 9.11–9.29) to compute E_ai, then E_a with H_B/H_θ/H_P or combined H_a (Eq. 9.27). EGL_a = E_a + Z_a (Eq. 9.29).
- **Each inflow pipe** → apply exit loss Eq. 9.31 to get EGL_o for that pipe.
- For supercritical downstream regime: initial E_aio = 0; rely on inlet control (Eqs. 9.17, 9.18).

### Step 8 — Repeat upstream — p.165
- Continue to each upstream pipe/structure until reaching terminal inlets.
- Branch systems: handle each branch separately after junction.

### Step 9 — Examine results — p.165
- **EGL < ground elevation** required at every structure.
- **EGL < pavement structure depth / adjacent features**.
- **Hydraulic drops at laterals are preferable** to supercritical conduit runs (hydraulic jumps hard to predict; "blowouts" risk).
- If EGL exceeds surface: enlarge pipes, lower inverts, recompute.

## Example 9.2 Scope (Worked Procedure — do not transcribe step-by-step) — p.165–177
Summarize at reference level:
- **Given:** Table 9.8 IDF (intensity 5–120 min), RCP n = 0.013, min D = 18 in, min cover = 3 ft.
- **Figure 9.10:** plan/section — 4-lane roadway, 3% slope, 3 inlets + access hole + outfall.
- **Table 9.9:** inlet drainage areas (0.64, 0.35, 0.32 ac), C = 0.73, Tc = 3, 2, 2 min (use 5-min min).
- **Steps 3a–3d:** preliminary sizing pipe 40→41→42→43→44 (18-in, 18-in, 24-in, 24-in; grades 3%, 3%, 0.1%, 1%; invert elevations computed with crown drops via Table 9.4 K_ah).
- **Steps 4–7 per pipe:** tailwater 333.5 ft; progressive HGL/EGL computation with full FHWA method. Demonstrates:
  - Submerged outfall case A at pipe 43–44 (RCP full flow, S_f from Eq. 9.4, H_f from Eq. 9.3).
  - Partial-flow case E at pipe 42–43 (plunging downstream).
  - Supercritical condition D at pipe 41–42 (hydraulic jump noted).
  - Terminal inlet (structure 40) with E_aio = 0 due to upstream supercritical regime.
- Full method applied: E_ai = max(E_aio, E_ais, E_aiu) with Eqs. 9.13–9.18; H_a combined via Eq. 9.27.
- **Output:** final HGL always below ground elevations, validating design.

**Executing agent instruction:** Reproduce Table 9.8, Table 9.9, Figures 9.10 & 9.11 references, and a *compact* step-by-step summary of Pipe 43–44 and Structure 43 (one full iteration of Steps 5–7) so reader can trace the method. Omit verbatim arithmetic for pipes 41–42, 40–41 — cite as worked in source.

## Tables from Example (reference)

### Table 9.8 — IDF data — p.166
| Time (min) | 5 | 10 | 15 | 20 | 30 | 40 | 50 | 60 | 120 |
|---|---|---|---|---|---|---|---|---|---|
| Intensity (in/h) | 7.1 | 5.9 | 5.1 | 4.5 | 3.5 | 3.0 | 2.6 | 2.4 | 1.4 |

### Table 9.9 — Drainage area info — p.166
| Structure | Type | DA (ac) | C | Tc (min) |
|---|---|---|---|---|
| 40 | Inlet | 0.64 | 0.73 | 3 |
| 41 | Inlet | 0.35 | 0.73 | 2 |
| 42 | Inlet | 0.32 | 0.73 | 2 |
| 43 | Access hole | n/a | n/a | n/a |
| 44 | Outlet | n/a | n/a | n/a |

## Tricky Points
- **EGL computation starts at outfall, goes upstream** — opposite direction from pipe sizing (which goes downstream). Common confusion.
- **Supercritical runs:** losses are **not propagated upstream**; recompute independently. Many software packages mishandle this.
- **Case B** uses "BOC_o + velocity head + exit loss" — the velocity head is at the computed partial-flow velocity, **not full-flow**.
- Hydraulic jumps inside conduits are acknowledged but not quantified; design should avoid them (prefer hydraulic drops at structures).
- **E_aio = 0** when downstream is supercritical (Step 7 note in Example at structure 41, p.175) — inlet control dominates; avoids circular dependency.
- In Example 9.2, Pipe 42–43 drops to 0.1% grade yet downstream is subcritical (case E recognized) — small-slope reaches can swing cases.
- The **approximate crown drop** done during preliminary sizing (Ch.9b Part 1 / Step 3) may over- or under-predict the FHWA method result; iterate if §9.4 reveals EGL issues.
- Table 9.6 Case C uses **"max of two"** — pick the larger EGL_o estimate (conservative).

## Figures to Reference
- Figure 9.9 Energy and hydraulic grade line illustration — p.163
- Figure 9.10 Roadway plan and section for Example 9.2 — p.167
- Figure 9.11 Storm drain profiles for Example 9.2 — p.168

## Cross-Manual Notes
- **PGCo SWM §8.3.3–8.3.4** — PGCo HGL evaluation; typically uses energy equation approach similar to HEC-22 §9.4 but with K_ah (Table 9.4 analogue) rather than FHWA method. Flag.
- **MDOT HDM Ch.5** — SHA HGL analysis procedure; may require FHWA method for state projects.
- HEC-19 (FHWA 2022b) for coincident flow at outfall tailwater.
- HEC-14 (FHWA 2006a) for energy dissipator at outfall if scour expected.
- For critical/normal depth of partial pipe flow, reference partial-flow charts (not reproduced here).

## Word Target
~1800–2200 words (procedure-heavy + worked example summary).
