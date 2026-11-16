# Spec — Ch.5 Part 2: Composite Gutters, Shallow Swales, Relative Capacities, Flow Time

**PDF pp.** 81–89 · **Manual pp.** 49–57
**Sections covered:** §5.3.2.2 (continued), §5.3.2.3, §5.3.3, §5.3.4, §5.3.5, §5.3.6
**Target output:** `ch05_pavement_drainage.md` (second half)

## Section List

- §5.3.2.2 Composite Gutters (continued; Example 5.2 iterative solution) (pp.49–51)
- §5.3.2.3 Gutters with Curved Sections (p.51) — refers to Appendix B for parabolic
- §5.3.3 Shallow Swale Sections (p.51)
  - §5.3.3.1 V-Sections — Examples 5.3 & 5.4 (pp.51–54)
  - §5.3.3.2 Circular Sections — Example 5.5 (pp.54–55)
- §5.3.4 Flow in Sag Vertical Curves (p.55)
- §5.3.5 Relative Flow Capacities (pp.55–56)
- §5.3.6 Gutter Flow Time — Example 5.6 (pp.56–57)

## Equations (checklist)

- **Eq. 5.5** `Qw = Q · Eo` — depressed-section flow (p.48, carries into p.49).
- **Eq. 5.6** `Qs = Q · (1 − Eo)` — side-section flow (p.48).
- **Eq. 5.7** `Eo = 1 / {1 + (Sw/Sx) / [(1 + (Sw/Sx)/((T/W)−1))^2.67 − 1]}` — depressed-section flow ratio (p.49). Variables: Sw ft/ft cross slope in depressed section; Sx base cross slope; T total spread; W depressed-section width.
- **Eq. 5.8** `Sw = Sx + a/W` — depressed cross slope (p.49). a = gutter depression (ft or in — convert).
- **Eq. 5.9** `Sx = (Sx1 · Sx2) / (Sx1 + Sx2)` — equivalent cross slope for V-section (p.51).
- **Eq. 5.10** `d/D = Ku · [(Qn) / (D^2.67 · SL^0.5)]^0.488` — circular gutter flow depth ratio (p.54). **Ku = 0.972 (CU), 1.179 (SI).** d = depth (ft); D = diameter (ft).
- **Eq. 5.11** `Tw = 2 · [r² − (r − d)²]^0.5` — width (chord) of circular gutter section (p.55). r = radius (ft).
- **Eq. 5.12** `(Sx1/Sx2)^1.67 = Q1/Q2` — relative capacity vs cross slope (p.56).
- **Eq. 5.13** `(SL1/SL2)^0.5 = Q1/Q2` — relative capacity vs longitudinal slope (p.56).
- **Eq. 5.14** `(T1/T2)^2.67 = Q1/Q2` — relative capacity vs spread (p.56).
- **Eq. 5.15** `Va = Ku · KG · [(T2^2.67 − T1^2.67) / (T2² − T1²)]` — average gutter velocity for travel time (p.56). **Ku = 0.84 (CU), 0.564 (SI).**
- **Eq. 5.16** `KG = (SL^0.5 · Sx^0.67) / n` — gutter geometry parameter (p.56).

## Figures (reference only, note which ones to cite)

- **Figure 5.3** Relative effects of spread, cross slope, and longitudinal slope on gutter capacity (p.57). Log-log chart. Cite as reference but do not reproduce.

## Numeric Limits / Requirements / Recommendations

- Depressed (composite) gutter example shows 70% greater capacity than straight-cross-slope gutter at equal spread `[HEC22 §5.3.5, p.55]`.
- At 4% cross slope, capacity is 10× that of 1% cross slope (and 3.2× that of 2%) `[HEC22 §5.3.5, p.56]`.
- **RECOMMENDED** Designers commonly use composite gutter approaching an inlet; depression may hazard bicycles `[HEC22 §5.3.2.2, p.48]`.
- V-section limit: assumes the full flow stays within the Sx1/Sx2 V; if spread exceeds V, use iterative composite approach `[HEC22 §5.3.3.1, pp.51–53]`.
- Check spread in sag vertical curves; may exceed design value — add inlets if so `[HEC22 §5.3.4, p.55]`.
- Negative→flatter grade transitions can increase spread due to reduced conveyance `[HEC22 §5.3.4, p.55]`.

## Example Computations to Include (keep step boxes verbatim)

- **Example 5.2 — Composite gutter** (pp.49–51): A) Q for T=8.2 ft = 2.3 cfs; B) T for Q=4.2 cfs = 11.1 ft. Iterative solution — show the assumed-Qs iteration loop.
- **Example 5.3 — V-shaped roadside shoulder gutter** (pp.51–52): design flow 1.77 cfs, final T = 8.31 ft after iteration.
- **Example 5.4 — V-shaped median shallow swale** (pp.53–54): A) spread for Q=24.7 cfs = 13.12 ft; B) Q for T=23 ft = 49 cfs.
- **Example 5.5 — Circular channel** (p.55): D=4.92 ft, SL=0.01, n=0.016, Q=17.6 cfs → d=0.98 ft, Tw=3.93 ft.
- **Example 5.6 — Gutter flow time** (pp.56–57): start; completes on p.57 in PDF. Capture KG=0.79 step.

## Tricky Points

- Eq. 5.7 has **no closed-form solution for T** — must iterate; the Example 5.2 iteration (steps B1–B8) is the canonical procedure. Keep the iteration loop in the summary.
- Eq. 5.10 uses `D^2.67` and the Ku values differ from Eq. 5.2 — do not cross-apply.
- `Ku` in Eq. 5.15 (0.84 CU / 0.564 SI) is a **flow-time** constant and distinct from the 0.56/0.376 gutter-discharge Ku.
- In Example 5.4 Step A3, the median is **halved** and treated as two composite gutters because of symmetry — explain this move clearly.
- Figure 5.3 reveals a counter-intuitive result: Sx has the strongest effect on gutter capacity, not SL. Note this explicitly.

## Cross-Manual Notes

- Gutter flow time (Eq. 5.15) feeds Tc computation in HEC-22 Ch.4 Rational Method — same Tc feeds SWM §8.2.1 and MDOT HDM §2.7.
- Appendix B (conveyance curves for parabolic sections) is referenced but outside this spec's page range; flag for separate summary if needed.
- MDOT HDM Ch.5 typically uses the composite gutter approach for state highway inlets; PGCo SWM Ch.8 defers to this level of detail.
