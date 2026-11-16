# Spec — HEC-22 Ch.9 §9.2–§9.3 Design Considerations + Preliminary Design (Part 1 of ch09b)

**PDF pages:** 189–194 | **HEC22 manual pages:** 157–162
**Output file:** `docs/knowledge/hec22/ch09b_design.md` (first half)

---

## Scope
Storm drain conduit design criteria — the user's top priority. Covers design storm frequency, time of concentration, minimum velocity/grade (self-cleaning), minimum/maximum cover, pipe alignment, maintenance considerations, and the preliminary design procedure (Steps 1–3).

## Section List
1. §9.2 Design Considerations (intro) — p.157
2. §9.2.1 Design Storm Frequency — p.157
3. §9.2.2 Time of Concentration and Discharge (+ Eq. 9.32) — p.158–159
4. §9.2.3 Minimum Velocity and Grades (+ Eq. 9.33) — p.159
5. §9.2.4 Cover, Location, and Alignment — p.160
6. §9.2.5 Maintenance — p.160–161
7. §9.3 Preliminary Design (Steps 1–3) — p.161–162

## Equations Checklist

### Eq. 9.32 — Contributing area for shorter Tc check (Rational Method) — p.159
```
A_c = A · (t_c1 / t_c2)
```
- A_c = part of larger primary area contributing during the shorter (impervious) Tc, ac (ha)
- A = area of larger primary area, ac (ha)
- t_c1 = Tc of smaller, less pervious area, min
- t_c2 = Tc of larger primary area, min

### Eq. 9.33 — Minimum slope from Manning's (velocity target) — p.159
```
S = K_u · [ n·V / D^0.67 ]²
```
- S = pipe slope, ft/ft (m/m)
- K_u = unit conversion constant = **2.87** CU (**6.35** SI)
- n = Manning's roughness
- V = target velocity, ft/s (m/s) — typically 3 ft/s minimum
- D = diameter, ft (m)

## Tables
None in §9.2–§9.3 (first half); Table 5.1 referenced from Ch.5 for design frequencies — do **not** reproduce; cite.

## Numeric Limits / Criteria Checklist (per shall/may/should wording — highest-value section)

### Design Storm Frequency (§9.2.1) — p.157
- **MINIMUM REQUIRED (state DOT typical)** Storm drain design frequency on major urban highways = **0.1 AEP (10-yr)**. [p.157]
- **MINIMUM REQUIRED (interstate)** Pluvial flooding check = **0.02 AEP (50-yr)**. [p.157]
- **REQUIRED at sag points** Use **0.02 AEP (50-yr)** to size inlet and conduit from sag — accumulates bypass from upstream inlets. [p.157]
- **ALTERNATIVE** Design upstream system to 0.02 AEP to minimize sag bypass. [p.157]
- **RECOMMENDED** Check storm = **0.01 AEP (100-yr)**; evaluates major system adequacy. [p.157]
- **DESIGN CRITERION** Maximum high water (HGL) at any inlet/access hole must stay below defined elevation to avoid surface flooding. [p.158]

### Time of Concentration (§9.2.2) — p.158–159
- **RECOMMENDED** Minimum Tc = **5 min** when total travel time to first inlet is less. [p.158]
- **REQUIRED** Size each inlet and conduit with its unique drainage area and Tc. [p.158]
- **ANALYSIS RULE** For highly impervious sub-area within larger area, perform **two Rational-Method calculations** and use the **larger Q**:
  1. Full area with weighted C and intensity at longest Tc.
  2. Reduced area A_c (Eq. 9.32) with weighted C and intensity at shorter Tc of impervious sub-area. [p.158–159]

### Minimum Velocity and Grades (§9.2.3) — p.159
- **REQUIRED (self-cleaning)** Full-flow velocity = **≥ 3 ft/s**. [p.159]
- **RECOMMENDED** Velocity should increase (slightly) downstream; drops cause sediment settlement. [callout p.159]
- **CAUTION** High velocities cause impact/abrasion damage from sand/gravel/cobbles — shorten pipe life. [callout p.159]
- **DESIGN TOOL** Eq. 9.33 computes minimum slope for target V (typically 3 ft/s) at given D, n.

### Cover, Location, and Alignment (§9.2.4) — p.160
- **RECOMMENDED minimum cover** = **3.0 ft** for highway applications (where possible); otherwise follow jurisdictional guidelines. [p.160]
- **REQUIRED** Where min cover not met, evaluate storm drain structural adequacy for imposed loads. [p.160]
- **REFERENCE** Load analysis per AISI 1983 (Handbook of Steel Drainage) and ACPA 1978 (Concrete Pipe Design Manual). [p.160]
- **CONSIDER** Pavement structure depth + subgrade compaction may drive deeper placement than minimum cover. [callout p.160]
- **ALIGNMENT** Place storm drains straight between access holes. [p.160]
- **PROHIBITED (practical)** Do not develop curved storm drains for **pipe diameters < 4.0 ft**. [p.160]
- **ALLOWABLE** For **D ≥ 4.0 ft**, use long-radius bends with radii matching manufacturer standard curves; avoid joint deflection. [p.160]
- **LOCATION TYPICAL** Behind curb or roadway near curb on public property; private easements add cost. [p.160]
- **VERTICAL ALIGNMENT governed by** outfall elevation, EGL/HGL management, utility avoidance (sanitary sewers = greatest challenge, then water/gas/electric/comm). [p.160]

### Maintenance (§9.2.5) — p.160–161
- **RECOMMENDED** Design to 3 ft/s min (§9.2.3) to reduce sedimentation. [p.161]
- **RECOMMENDED** Access hole spacing per Ch.8 criteria to enable cleaning. [p.161]
- **RECOMMENDED** Riprap aprons or energy dissipators at outlets to prevent scour. [p.161]
- **REFERENCE** Culvert Inspection Manual (FHWA 1986). [p.161]

### Preliminary Design Procedure (§9.3) — p.161–162
Three steps in this part (Steps 4–9 go into Part 2 under §9.4):
- **Step 1** — Prepare working plan/profile: storm drain locations, flow direction, structures, labels, existing utilities. [p.161]
- **Step 2** — Hydrologic parameters per inlet: run length, incremental DA, C (composite if needed), inlet Tc. [p.161–162]
- **Step 3** — Size and locate pipes (upstream first), compute per-pipe:
  - Total cumulative DA.
  - Cumulative (system) Tc = previous cumulative Tc + upstream pipe travel time.
  - Design Tc = larger of (inlet Tc, cumulative Tc).
  - Rainfall intensity i from IDF at design Tc.
  - Design Q via Rational Method.
  - Initial pipe slope ≈ roadway slope.
  - **Pipe size:** fit discharge; size to flow close to full at D/D ratio, but **not under pressure**. Prefer 6-in increments; 3-in increments (15, 21, 27, 33) more costly.
  - Full flow capacity (Eq. 9.2).
  - Full and design velocity (V = Q/A if full; from calcs if partial).
  - Conduit travel time = L / V_design.
  - **Crown drop** via Eq. 9.10 (Approximate Method) to pre-offset access hole losses.
  - Upstream and downstream invert elevations. [p.162]

## Figures to Reference
- None in text pages 157–162 other than callout boxes. Figures 9.10, 9.11 for Example 9.2 begin at p.167 (Part 2 territory).

## Tricky Points
- "AEP" (Annual Exceedance Probability): 0.1 AEP = 10-yr; 0.02 AEP = 50-yr; 0.01 AEP = 100-yr. Define on first use.
- **Sag-point rule is dual:** size sag pipe for 50-yr OR design upstream for 50-yr. Both are acceptable; decision affects system cost/flooding risk.
- Rational-Method **sub-area check** (Eq. 9.32) is subtle — common oversight; the shorter Tc from highly impervious area may dominate.
- K_u = 2.87 (Eq. 9.33) is yet another Manning conversion constant; distinct from K_V=0.59 and K_Q=0.46 in §9.1.3. Document all three to avoid confusion.
- Minimum cover: **3 ft is HEC-22 highway guidance**; PGCo/MDOT may differ. Cross-check before applying.
- Crown drop computed in Step 3 uses Approximate Method (Eq. 9.10), accepted here as a *pre-sizing* offset only — final HGL check in §9.4 uses FHWA method.
- Pipe sizing bias: designer chooses between a slightly smaller pipe under pressure vs. next-larger with freeboard — trade economy for safety margin.

## Cross-Manual Notes
- **PGCo SWM §8.3.3–8.3.4** — PGCo storm drain design criteria (min velocity, min cover, design frequency). Likely matches 10-yr design + 100-yr check and 2 ft min cover (differs from HEC-22's 3 ft). Flag discrepancy.
- **MDOT HDM Ch.5** — SHA storm drain design frequencies by road classification; may mandate 10-yr or 25-yr depending on highway type.
- Rational Method cross-refs: PGCo SWM §8.2.1; HDM §2.7; HEC-22 §4.2.2 (referenced here from §9.2.2).
- Min velocity 3 ft/s echoed in PGCo SWM and HDM.

## Word Target
~1500–1800 words. This is the single most prescriptive section of Ch.9 for PGCo users.
