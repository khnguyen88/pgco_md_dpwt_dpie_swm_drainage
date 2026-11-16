# Spec — Ch.5 Part 1: Spread, Surface Drainage, Gutter Flow Intro

**PDF pp.** 69–80 · **Manual pp.** 37–48
**Sections covered:** §5.0 intro, §5.1, §5.2, §5.3.0–§5.3.2.2 (start of Composite Gutters)
**Target output:** `ch05_pavement_drainage.md` (first half)

## Section List

- Ch.5 intro (p.37)
- §5.1 Spread (p.37)
  - §5.1.1 Design Frequency and Spread (p.37)
  - §5.1.2 Check Storm Frequency and Spread (p.38)
- §5.2 Surface Drainage (p.39)
  - §5.2.1 Hydroplaning (p.39)
  - §5.2.2 Longitudinal Grade (p.40)
  - §5.2.3 Cross (Transverse) Slope (p.41)
  - §5.2.4 Surface Conveyance — Curb & Gutter, Roadside/Median (p.42)
  - §5.2.5 Other Surface Features — Bridge Decks, Median Barriers, Superelevated Horizontal Curves, Roundabouts, Porous Pavement (pp.42–46)
- §5.3 Flow in Gutters (p.46)
  - §5.3.1 Capacity Relationship — gutter flow equation (p.47)
  - §5.3.2 Conventional Curb and Gutter Sections
    - §5.3.2.1 Uniform Cross Slope — Example 5.1 (p.48)
    - §5.3.2.2 Composite Gutters — start (p.48)

## Equations (checklist — every equation must appear in the summary with variables, units, Ku values)

- **Eq. 5.1** `K = L / (G2 − G1)` — vertical curve constant (p.40). K ft/percent (m/percent); L ft (m); Gi percent. Note stated threshold: for drainage in sag vertical curves, `K ≤ 167 ft/percent (50 SI)` keeps ≥ 0.3% grade within 50 ft of low point.
- **Eq. 5.2** `Q = (Ku/n) · Sx^1.67 · SL^0.5 · T^2.67` — gutter flow (p.47).
  - Q ft³/s (m³/s); n Manning's; Sx cross slope ft/ft; SL longitudinal grade ft/ft; T spread ft (m).
  - **Ku = 0.56 (CU), 0.376 (SI).**
- **Eq. 5.3** `V = (2Ku/n) · Sx^0.67 · SL^0.5 · T^0.67` — gutter velocity (p.47). Same Ku.
- **Eq. 5.4** `T = [Q n / (Ku · Sx^1.67 · SL^0.5)]^0.375` — spread from flow (p.47).

## Tables (checklist — reproduce verbatim with footnote)

- **Table 5.1 — Example minimum design frequency and spread** (p.38). Rows: Interstate / Principal arterial (speed <45 mph, >45 mph, sag) / Major or minor collector (<45, >45, sag) / Local streets (Low ADT, High ADT, Sag Point). Columns: Road Classification · Context · Design Frequency (AEP) · Design Spread. AEP values 0.02, 0.1, 0.2.
- **Table 5.2 — Typical pavement cross slopes** (p.41). Rows: High-type 2-lane (0.015–0.020); High-type ≥3-lane per direction (0.015–0.04, increase 0.005–0.010 per lane); Intermediate (0.015–0.030); Low-type (0.020–0.060); Bituminous/concrete shoulders (0.020–0.060); Shoulders with curbs (≥0.040). Footnote on high-/intermediate-/low-type definition.
- **Table 5.3 — Manning's n for street and pavement gutters** (p.47). Rows: concrete gutter troweled (0.012); asphalt smooth (0.013); asphalt rough (0.016); asphalt smooth w/ concrete gutter (0.013); asphalt rough w/ concrete gutter (0.015); concrete pavement float (0.014); concrete pavement broom (0.016). **Footnote: increase n by 0.002 on small slopes where sediment may accumulate.**

## Numeric Limits / Requirements / Recommendations (every bullet gets a page cite + label)

- **RECOMMENDED** Table 5.1 provides example minimum design AEP and spread for 6 road classifications; use for intermediate facility selection `[HEC22 §5.1.1, p.38]`.
- **RECOMMENDED** Check storm examples: 1) one lane open to traffic, 2) one lane free of water `[HEC22 §5.1.2, p.39]`.
- Hydroplaning begins at ~55 mph with water depth 0.08 in; may occur at lower speeds `[HEC22 §5.2.1, p.39]`.
- **RECOMMENDED** Mitigations: shorter drainage path, increased texture (grooving/chip seal), open-graded asphalt, additional drainage structures `[HEC22 §5.2.1, p.40]`.
- **RECOMMENDED** Desirable gutter grade ≥ 0.5% for curbed pavement; absolute minimum 0.3% `[HEC22 §5.2.2, p.40]`.
- **RECOMMENDED** In sag vertical curves maintain ≥ 0.3% within 50 ft of low point; `K ≤ 167 ft/percent (50 SI)` `[HEC22 §5.2.2, p.40]`.
- Cross slope ≤ 2% has little effect on steering/vehicle stability; 2.5% acceptable in intense-rainfall areas `[HEC22 §5.2.3, p.41]`.
- **RECOMMENDED "Lessons from Experience: Avoiding Slippery Slopes"** (blue box, p.41): on ≥3 same-direction lanes increase cross slope of lower lanes by 0.5–1% per lane, not exceeding 4% total; slope inside lanes toward depressed medians; increase cross slope at zero-grade vertical curves; slope shoulders away from pavement.
- Typical conventional gutter widths 1.0–3.0 ft `[HEC22 §5.3.2, p.48]`.
- Bridge deck drainage: drains have smaller openings and clog easily; avoid zero longitudinal grades and sag vertical curves on bridges; intercept gutter flow before bridge `[HEC22 §5.2.5.1, pp.42–43]`.
- Superelevation design: max rates typically 8% (temperate), 6% (snow/ice areas); watch cross-slope zero crossings for ponding `[HEC22 §5.2.5.3, p.43–44]`.
- Roundabout central islands should be **elevated** in all classifications; adverse cross slope on circulatory roadway `[HEC22 §5.2.5.4, p.45]`.
- Porous pavement: minor effect on moderate/large events, some effect on small storms `[HEC22 §5.2.5.5, p.46]`.

## Example Computations to Include

- **Example 5.1 — Uniform triangular gutter** (p.48): given SL=0.010, Sx=0.020, n=0.016; spread for Q=1.8 cfs = 9.0 ft; Q for T=8.2 ft = 1.4 cfs. Keep the two step boxes verbatim.

## Tricky Points

- Eq. 5.2 is a modified Manning's equation (Izzard 1946) — the resistance of the curb face is **neglected**; do not try to add curb-face wetted perimeter.
- Watch units: SL and Sx are both ft/ft (dimensionless); K in Eq. 5.1 is ft/percent (do **not** convert percent to decimal).
- Figure 5.2 defines the three conventional cross-sections (Uniform, Composite, Parabolic) and three shallow-swale sections (V, V-median, Circular). The symbols W, Ts, Sx, Sw, a appear in later composite gutter equations — define them here.
- Table 5.3 footnote on `+0.002 for small-slope sediment` is easy to overlook.

## Cross-Manual Notes

- SWM Ch.8 — PGCo SWM relies on Rational Method and Manning's but does not detail pavement spread criteria; use HEC-22 Ch.5 values for state highway projects in PG County. MDOT HDM Ch.5 covers inlets on state highways; HEC-22 §5.1 feeds those criteria.
- Table 5.1 AEPs correspond to 2-yr, 5-yr, 10-yr, 50-yr return periods; PGCo SWM §8 uses 10-yr for minor storm drain, 100-yr check.
- Eq. 5.1 K-value limit matches AASHTO Policy on Geometric Design; MDOT HDM Ch.5 cites the same.
