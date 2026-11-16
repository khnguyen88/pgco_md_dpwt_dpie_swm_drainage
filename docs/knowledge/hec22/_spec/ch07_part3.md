# Spec — Ch.7 Part 3: Interception Capacity of Inlets in Sag Locations

**PDF pp.** 137–146 · **Manual pp.** 105–114
**Sections covered:** §7.3 Interception Capacity of Inlets in Sag Locations — intro, §7.3.1 Grate Inlets in Sags, §7.3.2 Curb-Opening Inlets, §7.3.3 Slotted Inlets, §7.3.4 Combination Inlets
**Target output:** `ch07c_inlets_in_sags.md`

## Section List

- §7.3 Intro — weir vs orifice transition; clogging criticality in sags (p.105)
- §7.3.1 Grate Inlets in Sags (pp.106–108) — Eqs. 7.14, 7.15; Table 7.5 opening ratios; Example 7.5
- §7.3.2 Curb-Opening Inlets in Sags (pp.109–111) — Eqs. 7.16, 7.17, 7.18, 7.19; throat configurations; Example 7.6
- §7.3.3 Slotted Inlets in Sags (pp.112–113) — Eqs. 7.20, 7.21; Example 7.7
- §7.3.4 Combination Inlets in Sags (pp.113–114) — Example 7.8

## Equations (checklist — every constant verbatim)

**Grate inlet in sag (§7.3.1):**
- **Eq. 7.14** `Qi = Cw · √(2g) · P · d^1.5` — weir flow (p.106). **Cw ≈ 0.37** (typical). P = grate perimeter disregarding curb side, ft (m); d = average depth across grate, ft (m); g = 32.2 ft/s² (9.81 m/s²). Perimeter P = L + 2W for a grate at a curb.
- **Eq. 7.15** `Qi = Co · Ag · (2g·d)^0.5` — orifice flow (p.106). **Co ≈ 0.67** (typical). Ag = clear opening area of grate ft² (m²); d = average depth across grate.

**Curb-opening inlet in sag (§7.3.2):**
- **Eq. 7.16** `Qi = Cw · √(2g) · L · d^1.5` — undepressed curb opening weir flow (p.109). **Cw ≈ 0.37.** L = curb-opening length ft (m); d = depth at curb ft (m). Applies while depth ≤ h (opening height).
- **Eq. 7.17** `Qi = Cw · √(2g) · (L + 1.8W) · d^1.5` — depressed curb opening weir flow (p.109). **Cw ≈ 0.29.** W = lateral width of depression ft (m); d = depth at curb measured from pavement cross slope Sx.
- **Eq. 7.18** `di ≤ h = d + a` — weir regime depth limit for depressed inlet (p.110). di = depth at curb with local depression; h = curb-opening height; a = depth of depression.
- **Eq. 7.19** `Qi = Co · Ao · (2g · do)^0.5` — orifice flow for curb opening (depressed or not) (p.110). **Co ≈ 0.67.** Ao = clear area of opening ft² (m²); do = effective head on center of orifice throat ft (m).

**Throat configurations for do** (Figure 7.17, p.111):
- Horizontal throat: `do = di − h/2`
- Inclined throat: `do = di − (h/2) · sin(θ)`
- Vertical throat: `do = di`

**Slotted inlet in sag (§7.3.3):**
- **Eq. 7.20** `Qi = Cw · √(2g) · L · d^1.5` — weir flow (p.112). **Cw ≈ 0.31** (typical). Applies at d below ~2 in.
- **Eq. 7.21** `Qi = Co · L · W · (2g · d)^0.5` — orifice flow (p.113). **Co ≈ 0.8.** W = slot width ft (m). Orifice applies at depth above ~5 in.

## Tables (verbatim)

- **Table 7.5 — Grate opening ratios** (p.107). Grate / Opening Ratio:
  - P-1-7/8-4 (laboratory tested): 0.8
  - P-1-7/8: 0.9
  - P-1-1/8 (laboratory tested): 0.6
  - Reticuline: 0.8
  - Curved vane (laboratory tested): 0.35
  - 30° tilt-bar: 0.34
  - Footnote: "*Laboratory tested."

## Figures (reference only)

- **Figure 7.15** Profile and plan view grate definition sketch (p.106). Defines d = (d1 + d2)/2, d2 at curb, d1 on grate edge.
- **Figure 7.16** Curb-opening inlet definition sketch (p.109). Defines h, a, W, d, L.
- **Figure 7.17** Curb-opening throat configurations: horizontal, inclined, vertical (p.111).

## Numeric Limits / Requirements / Recommendations

- Inlets in sag operate as **weir** at low depths, **orifice** at greater depths; between there is a **transition zone**; design using the **more conservative** of the two `[HEC22 §7.3, p.105]`.
- **Clogging total or partial** at sag inlets can cause hazardous ponding — all runoff must pass through the inlet `[HEC22 §7.3, p.105]`.
- **RECOMMENDED** Prefer combination or curb-opening inlets over grate-only at sag points `[HEC22 §7.3, p.105]`.
- Curb opening acts as orifice at `d > 1.4 × h` (opening height) `[HEC22 §7.3.2, p.110]`.
- For curb openings **L > 12 ft**, Eq. 7.16 (undepressed) is most accurate — even for depressed (p.110).
- Slotted inlets operate as weir for `d ≲ 2 in`, orifice for `d ≳ 5 in`; transition between `[HEC22 §7.3.3, p.112–113]`.
- Limit of applicability: Eq. 7.17 valid for depths that still yield weir flow; use `di ≤ h = d + a` as the cutoff test.
- **Clogging modeling**: reduce perimeter for weir flow; reduce area for orifice flow; acknowledge a clogging event may affect one more than the other (e.g., leaves may block 25% of opening area but a smaller % of perimeter) `[HEC22 §7.3.1, p.107]`.
- Example 7.5 convention: assume **50% clogging from the curb side** (common lab/design assumption). Double 2×3 ft grate selected for weir, single 2×3 ft for orifice; weir controls at larger required grate.
- Example 7.8: at 100% grate clogging, depth doubles and spread doubles — justification for combination inlets at sags `[HEC22 §7.3.4, p.114]`.

## Example Computations to Include

- **Example 7.5 — Grate inlet in sag** (pp.107–108). Determine required perimeter (Eq. 7.14) without and with 50% clogging; double 2×3 ft grate; check Eq. 7.15 orifice depth ensures weir controls.
- **Example 7.6 — Curb inlet in sag** (pp.111–112). A) undepressed Qi = 1.6 cfs; B) depressed Qi = 1.7 cfs (~7% increase).
- **Example 7.7 — Slotted inlet in sag** (p.113). Length for max depth 3.6 in: weir = 12.0 ft (controls); orifice = 9.6 ft.
- **Example 7.8 — Combination inlet in sag** (pp.113–114). No clogging: d=0.36 ft, T=13 ft; 100% grate clogged: d=0.74 ft, T=24.7 ft — orifice flow controls with clogging.

## Tricky Points

- Perimeter P for grate at a curb is **L + 2W** (3 sides — the curb side is disregarded as noted below Eq. 7.14 and in Example 7.5 Step 1).
- **d (average depth across grate)** = (d1 + d2)/2 — NOT d2 alone. d2 = T · Sx is depth at the curb; d is less.
- Ao for curb opening = **L × h** (length × opening height), NOT L × W. Clarify this in Example 7.8 Step 3: Ao = 4 · 0.325 = 1.3 ft².
- For inclined throat, θ is measured from horizontal; Figure 7.17(b) illustrates — show sin(θ) factor.
- **Clogging scenario sensitivity**: effective perimeter and effective opening area may clog at different rates; the manual's example uses the **same** 50% factor for simplicity but cautions against it.
- Example 7.8 uses Co = 0.67 for orifice-flow combo with 100% grate clog — the **curb opening alone** is driving interception, so Ao is curb-opening area.

## Cross-Manual Notes

- SWM Ch.8 — PGCo SWM requires 100-yr check storm at sag inlets; combination inlets are standard at sag points.
- MDOT HDM Ch.5 adopts these same weir/orifice equations; MDOT standard spec for sag inlets requires combination with flanking inlets (see spec Part 4).
- The weir coefficients Cw = 0.37 (grate), 0.37 (curb undepressed), 0.29 (curb depressed), 0.31 (slot) and orifice Co = 0.67 (grate, curb), 0.8 (slot) are HEC-22 **typical** values — projects may use agency-specific values. State the HEC-22 defaults as the baseline.
