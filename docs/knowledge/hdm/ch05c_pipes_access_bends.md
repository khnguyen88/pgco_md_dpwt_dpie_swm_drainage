# HDM Ch.5 — Pipes, Outfall Stability, Access Holes, Bend Structures
**Source:** `docs/manuals/MDOTSHADrainageManual.pdf`
**Pages:** 5-21 to 5-23 (PDF pages 159–161); §5.3.4–§5.3.7 only. Eqs 5.17–5.18 (start of §5.4, pp.5-23 to 5-24) belong to `ch05d_hgl_analysis_roadway.md`.

## Overview
This slice covers the physical design rules for closed storm drain conduits in MDOT SHA systems: minimum pipe sizes (longitudinal vs. transverse), pipe material/cover/service-life hooks into Chapter 4, sizing by full-flow Manning capacity, minimum slope and velocity, outfall stability, access hole (manhole) placement and geometry, and bend structures with the bend-length and tangent-length equations (Eqs 5.15, 5.16). Reviewers use it to check pipe sizes, slopes, structure spacing and outfall protection on a storm drain plan.

Classification key (per manual verb): **REQUIRED** (shall/must) · **ALLOWABLE** (may) · **RECOMMENDED** (should/desirable/encouraged) · **PROHIBITED** (shall not).

## §5.3.4 Pipes

### A. General [HDM §5.3.4.A, p.5-21]
- **REQUIRED** — Storm drain pipe material must comply with Chapter 4, §4.10 [HDM §5.3.4.A, p.5-21].
- **ALLOWABLE (restricted)** — Corrugated metal pipe (CMP) arch and elliptical reinforced concrete pipe (RCP) may be used only where lack of available cover makes round pipe impractical, or where their use is dictated by hydraulic considerations [HDM §5.3.4.A, p.5-21].
- **REQUIRED** — Minimum pipe cover per §4.9.4 [HDM §5.3.4.A, p.5-21].
- **REQUIRED** — Minimum pipe material service life: **50 years**; see §4.10 for additional service life guidance [HDM §5.3.4.A, p.5-21].

### Minimum pipe sizes (closed storm drain systems) [HDM §5.3.4.A, p.5-21; Fig. 5-5, p.5-21]

| Pipe type | Minimum diameter | Condition | Class |
|-----------|------------------|-----------|-------|
| Longitudinal | 15 in | Only between the first two structures (and only for longitudinal pipes) | **REQUIRED** (shall not be less) |
| Longitudinal | 18 in | All remaining longitudinal pipes (thereafter) | **REQUIRED** |
| Transverse | 18 in | Pipe length 60 ft or less | **REQUIRED** |
| Transverse | 24 in | Pipe length greater than 60 ft | **REQUIRED** |

- Anything smaller than the above is **PROHIBITED** ("shall not be less than") [HDM §5.3.4.A, p.5-21].
- Fig. 5-5 (Minimum Pipe Sizes) [p.5-21]: plan sketch of an inlet-and-trunk-line layout. It labels the first longitudinal reach "15 in (only between first two structures and only for longitudinal pipes)", downstream longitudinal reaches "18 in minimum (for remaining longitudinal pipes)", and the pipes running from curb inlets to the trunk line "Transverse pipes: 18 in (pipe length 60 ft or less), 24 in (pipe length over 60 ft)".

### B. Design [HDM §5.3.4.B, pp.5-21 to 5-22]
- **REQUIRED** — Size all closed systems initially so that full-flow capacity is slightly greater than the flow computed for the design storm required by Table 5-1 [HDM §5.3.4.B, p.5-21].
- **REQUIRED** — Determine full-flow capacity with Manning's formula, using the roughness coefficient *n* from HDM Table 4-13 (see §4.15) [HDM §5.3.4.B, p.5-21].
- **RECOMMENDED** — Desirable minimum velocity in pipes flowing full: **3 ft/s** [HDM §5.3.4.B, p.5-21].
- **REQUIRED** — Minimum pipe slope for closed storm drain systems: **0.50 %** [HDM §5.3.4.B, p.5-21].
- **REQUIRED** — Pipes shall carry the **total** flow from the design storm at any location, even though on-grade inlets are spaced to pick up only a portion of gutter flow [HDM §5.3.4.B, p.5-22].
- **REQUIRED** — Tabulate storm drain flow computations on Figure 5-16 (Storm Sewer Design Form) or another format approved by the Highway Hydraulics Division (HHD) [HDM §5.3.4.B, p.5-22]. *(Wording is "Tabulate ... using Figure 5-16 or other formats approved by HHD"; treated as REQUIRED.)*

Manning's equation used for full-flow capacity (U.S. customary; the form reappears solved for slope as Eq. 5.18 in ch05d):
```
Q = (1.486 / n) · A · R^(2/3) · S^(1/2)
```
- Q = full-flow capacity (ft³/s) | n = Manning's roughness coefficient (HDM Table 4-13) | A = flow area (ft²) | R = hydraulic radius = A / WP (ft) | S = pipe slope (ft/ft)

## §5.3.5 Storm Drain Outfall Stability [HDM §5.3.5, p.5-22]
- **RECOMMENDED** — Evaluate stability at the storm drain outfall, and provide the type of dissipation appropriate for velocity, pipe size, discharge and site constraints ("should be evaluated ... should provide").
- **REQUIRED** — Outfall must be stable for the **10-year storm** (minimum design storm for outfall stability; independent of the Table 5-1 design storm).
- **REQUIRED** — If the outlet discharges downstream of a headwall or flow entrance that could be considered a culvert, culvert outlet protection per §4.8 must be provided.
- **RECOMMENDED** — Storm drains that function as spillways for Stormwater Management (SWM) facilities should be designed for outfall stability for the design storm **or the 10-year storm, whichever is greater**.

## §5.3.6 Access Holes [HDM §5.3.6, p.5-22]
Access holes (manholes) provide entry to continuous underground storm drains for inspection and cleanup. Grate inlets can be used in lieu of manholes when entry to the system can be provided at the grate inlet.

**Locations (RECOMMENDED — "should be located")**
- Where two or more storm drains converge.
- Where cleanouts or inspections, or both, may be required.
- Where storm drain alignment or grade changes.

**Spacing and placement**
- **REQUIRED** — Access holes must be provided when the length of pipe exceeds **400 ft** (maximum spacing) [HDM §5.3.6, p.5-22].
- **RECOMMENDED** — Closer spacing is encouraged for low-slope pipes (**< 1 %**), small-diameter pipes (**< 18 in**), and pipes especially subject to sediment and debris [HDM §5.3.6, p.5-22].
- **REQUIRED** — When a state-maintained storm drain system connects to a local, federal, or private system, ensure there is an access hole near the state right-of-way boundary [HDM §5.3.6, p.5-22]. (Imperative "ensure".)

**Structure geometry**
- **REQUIRED** — The outside diameter of all pipes entering the access hole or inlet structure shall fit between the faces of the walls [HDM §5.3.6, p.5-22].
- **REQUIRED** — Minimum structural leg width between adjacent pipe openings: **6 in** [HDM §5.3.6, p.5-22] (same 6 in as §5.2.3).
- **REQUIRED** — Where two or more pipes connect to an access hole or inlet structure, provide **channeled half-benching inverts**; see Figs 5-12 to 5-14 (§5.7) for typical benching and channelization configurations [HDM §5.3.6, p.5-22].

## §5.3.7 Bend Structures [HDM §5.3.7, pp.5-22 to 5-23]
Bend structures reduce energy losses.

- **RECOMMENDED** — Provide bend structures on all storm drains **30 in diameter and larger** where the bend length from Eq. 5.15 is **greater than 5 ft** [HDM §5.3.7, p.5-22]. Both conditions apply jointly (e.g., a 4 ft bend on a 36 in pipe does not trigger it). Compute L first.
- **RECOMMENDED** — Radius of bend: minimum **2½ × pipe diameter** [HDM §5.3.7, p.5-22].
- **REQUIRED** — Bend structures shall include an access hole where, in the designer's judgment, a means of physical access may be necessary for maintenance [HDM §5.3.7, p.5-23].

```
L = 2 π R (Δ / 360)          (Eq. 5.15 Bend Length)   [HDM Eq. 5.15, p.5-22]
T = R · tan(½ Δ)             (Eq. 5.16 Tangent Length) [HDM Eq. 5.16, p.5-22]
```
- L = length of bend (ft)
- Δ = deflection angle (degrees)
- R = radius at centerline of bend (ft)
- T = tangent length (ft)

(Variable definitions printed at top of p.5-23.)

## Allowable / Required / Prohibited Summary

**REQUIRED**
- Pipe material per §4.10; min. cover per §4.9.4; 50-yr min. material service life [p.5-21].
- Min. longitudinal diameter 15 in (first two structures only), 18 in thereafter [p.5-21].
- Min. transverse diameter 18 in (length ≤ 60 ft), 24 in (length > 60 ft) [p.5-21].
- Initial sizing: full-flow capacity slightly greater than Table 5-1 design-storm flow, via Manning with Table 4-13 *n* [p.5-21].
- Minimum pipe slope 0.50 % [p.5-21].
- Pipes carry total design-storm flow at any location [p.5-22].
- Tabulate on Fig. 5-16 or HHD-approved format [p.5-22].
- Outfall stable for the 10-year storm; §4.8 outlet protection if the outlet is culvert-like [p.5-22].
- Access hole where pipe length exceeds 400 ft; access hole near state ROW boundary at connections to local/federal/private systems [p.5-22].
- Pipe OD fits between structure wall faces; 6 in min. leg width between openings; channeled half-benching for 2+ pipes [p.5-22].
- Bend structures include an access hole where maintenance access may be necessary [p.5-23].

**ALLOWABLE**
- CMP arch / elliptical RCP only when cover is lacking or hydraulics dictate [p.5-21].
- Grate inlets in lieu of manholes where entry can be provided at the grate [p.5-22].

**RECOMMENDED**
- Desirable min. full-flow velocity 3 ft/s [p.5-21].
- Evaluate outfall stability and provide appropriate dissipation; spillway storm drains stable for design storm or 10-yr, whichever is greater [p.5-22].
- Access holes at confluences, cleanout/inspection points, and alignment/grade changes; closer spacing for slope < 1 %, diameter < 18 in, or sediment/debris-prone lines [p.5-22].
- Bend structures on pipes ≥ 30 in where L > 5 ft; bend radius ≥ 2.5 × diameter [p.5-22].

**PROHIBITED**
- Longitudinal pipes smaller than 15 in (first two structures) / 18 in (thereafter); transverse pipes smaller than 18 in / 24 in per length rule [p.5-21].

## Cross-Manual Notes
- HDM §4.9.4 — minimum pipe cover (Fig. 4-8); HDM §4.10 — pipe material and 50-yr service life; HDM Table 4-13 / §4.15 — Manning's *n*; HDM §4.8 — culvert outlet protection.
- HDM §5.2.3 — 6 in leg width precedent; HDM §5.2.5.B — minimum velocity discussion (see Key Points); HDM Figs 5-12 to 5-14 (§5.7) — benching/channelization; Fig. 5-16 — Storm Sewer Design Form.
- HDM Ch.5 §5.4 (ch05d) — Eq. 5.18 is Manning's equation solved for slope; Eq. 5.19 uses *K_b* (Table 5-4) for bend, manhole and inlet structure losses.
- HEC-22 [HEC22 Ch.7] — energy losses at structures; HEC-22 Ch.4–5 for conduit/access hole practice.
- PGCo SWM Ch.8 — PGCo storm drain sizing parallels; the PGCo minimum velocity (commonly cited as 2 fps) was not verified against the SWM manual for this file and should be checked before comparing with HDM.

## Key Points / Notes
- **Verb correction vs. the working spec:** The spec lists the bend-structure rule (≥ 30 in, L > 5 ft, radius ≥ 2.5D) as REQUIRED. The manual text (p.5-22) says bend structures "should be provided" and radius "should be a minimum of 2½ times the pipe diameter", so they are classified RECOMMENDED here. Likewise the outfall "should be evaluated" and the SWM-spillway outfall rule use "should" and are RECOMMENDED; only "outfall must be stable for the 10-year storm" and "culvert outlet protection must be provided" are REQUIRED.
- **Three-tier minimum pipe size:** 15 in only between the first two structures (longitudinal), 18 in thereafter, and transverse by length (18 in ≤ 60 ft; 24 in > 60 ft). Fig. 5-5 is the visual check.
- **Velocity:** §5.3.4.B gives 3 ft/s as the *desirable* minimum full-flow velocity (RECOMMENDED). The spec cites a 2.5 ft/s figure in §5.2.5.B (Ch.5 Part 1); that section is outside the pages read here, so reconcile it against `ch05a_overview_design_spread.md`.
- **Outfall storm is the 10-year**, not the Table 5-1 design storm, except SWM spillways (greater of design storm or 10-yr). This is separate from the HGL check criteria in §5.3.1.
- **400 ft access hole spacing** is a hard limit ("must"); the 1 % / 18 in / debris criteria only encourage closer spacing.
- The top of p.5-21 carries the tail end of the §5.3.3 orifice-flow variable list (*d_o*, *d_i*) and the standard MDOT SHA local gutter depression of *a* = 1.5 in (weir and orifice flow, "subject to change"); that belongs to `ch05b_inlet_design.md`.
- Regulatory flags: SWM facility spillway outfalls (SWM Ch.8 / MDE) and state ROW boundary connection to local/federal/private systems (access hole requirement). No Chesapeake Bay Critical Area, NPDES, or FEMA triggers appear on these pages.
