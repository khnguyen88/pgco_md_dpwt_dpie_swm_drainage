# HDM Ch.5 Part 3 Spec — Pipes, Outfall Stability, Access Holes, Bend Structures, HGL Setup

**PDF pages:** 159–162 | **Manual pages:** 5-21 to 5-24
**Output files this feeds:**
- Primarily `hdm/ch05c_pipes_access_bends.md` (through end of §5.3.7)
- Also seeds the opening of `hdm/ch05d_hgl_analysis_roadway.md` (§5.4.1 A–B,
  Eqs 5.17 & 5.18, which are completed in Part 4)

**One-line description:** Pipe design rules (min sizes, slope, velocity), storm
drain outfall stability, access-hole spacing/placement, bend structures with
length/tangent geometry (Eqs 5.15, 5.16), and the beginning of HGL calculation
(beginning elevation and frictional head loss — Eqs 5.17, 5.18).

---

## Section List

- §5.3.4 Pipes
  - A. General (min sizes, cover, service life) (p.5-21)
  - B. Design (sizing, min velocity, min slope) (p.5-21 to 5-22)
- §5.3.5 Storm Drain Outfall Stability (p.5-22)
- §5.3.6 Access Holes (p.5-22)
- §5.3.7 Bend Structures — Eqs 5.15, 5.16 (p.5-22 to 5-23)
- §5.4 Analysis
  - §5.4.1 Hydraulic Gradient Calculations
    - A. Beginning Elevation (p.5-23)
    - B. Pipe and Structure Losses — Eq 5.17 Frictional Head Loss, Eq 5.18
      Frictional Pipe Slope; introduces Fig 5-6 (p.5-23 to 5-24)

---

## Equations

### Eq. 5.15 — Bend Length [p.5-22]
```
L = 2 π R (Δ / 360)
```
- L = length of bend (ft)
- R = radius at centerline of bend (ft)
- Δ = deflection angle (degrees)

### Eq. 5.16 — Tangent Length [p.5-22]
```
T = R · tan(½ Δ)
```
- T = tangent length (ft)
- R = radius (ft)
- Δ = deflection angle (degrees)

### Eq. 5.17 — Frictional Head Loss [p.5-23]
```
H_f = S_f · L
```
- H_f = frictional head loss (ft)
- S_f = frictional slope of pipe = slope of HGL (ft/ft)
- L = length of pipe between structures (ft)

### Eq. 5.18 — Frictional Pipe Slope [p.5-24]
```
S_f = [ Q · n / (1.486 · A · R^(2/3)) ]^2
```
- Q = rate of flow (ft³/s)
- n = Manning's roughness coefficient
- A = flow area (ft²)
- R = hydraulic radius = A / WP (ft)
- WP = wetted perimeter (ft)
- S_f = HGL slope (ft/ft)
- Note: this is Manning's equation solved for slope.

---

## Figures

- **Fig 5-5 Minimum Pipe Sizes** [p.5-21] — graphic of a tee junction showing:
  longitudinal 15" allowed only between first two structures, 18" minimum
  thereafter; transverse pipes 18" for pipe length ≤ 60 ft, 24" for length > 60 ft.
- **Fig 5-6 Pipe and Structure Losses** [p.5-24, continues into Part 4] — HGL
  profile sketch with points 1, 2, 3 and structures A, B; shows that H_f is
  added to E_1 to get E_2, then structure loss H_b is added to get E_3.

---

## Tables

None in this page range (Table 5-4 Kb values is in §5.7 Design Aids, Part 5).

---

## Numeric Limits / Requirements Checklist

**§5.3.4.A General — Pipes (p.5-21)**
- **REQUIRED** — Pipe material per Chapter 4 §4.10.
- **ALLOWABLE (only)** — CMP arch and elliptical RCP only when lack of cover
  makes round pipe impractical OR when hydraulically dictated.
- **REQUIRED** — Minimum pipe cover per §4.9.4.
- **REQUIRED** — 50-year minimum pipe material service life (see §4.10).
- **REQUIRED** — Longitudinal pipe minimum diameters (closed systems):
  - 15" between the first two structures only
  - 18" between all subsequent structures
- **REQUIRED** — Transverse pipe minimum diameters:
  - 18" for pipe length ≤ 60 ft
  - 24" for pipe length > 60 ft

**§5.3.4.B Design (p.5-21 to 5-22)**
- **REQUIRED** — Initial sizing so full-flow capacity slightly exceeds the
  Table 5-1 design storm computed flow.
- **REQUIRED** — Full-flow capacity determined via Manning's with n from
  HDM Table 4-13 (Ch. 4 §4.15).
- **RECOMMENDED** — Desirable minimum full-flow velocity = 3.0 fps.
- **REQUIRED** — Minimum pipe slope (closed storm drain) = 0.50%.
- **REQUIRED** — Design pipes to carry total design-storm flow at any location
  (even though on-grade inlets intercept only a portion — the pipe downstream
  still carries full flow).
- **REQUIRED** — Tabulate flow computations on Figure 5-16 Storm Sewer Design
  Form or HHD-approved format.

**§5.3.5 Outfall Stability (p.5-22)**
- **REQUIRED** — Evaluate outfall stability; provide dissipation appropriate
  for velocity, size, discharge, and site constraints.
- **REQUIRED** — Outfall stable for the 10-year storm (minimum).
- **REQUIRED** — If outfall discharges downstream of a headwall or flow
  entrance (i.e., classed as a culvert), use §4.8 culvert outlet protection.
- **REQUIRED** — Storm drains that serve as spillways for SWM facilities must be
  stable for design storm OR 10-year, whichever is greater.

**§5.3.6 Access Holes (p.5-22)**
- Locations where access holes should be located (list):
  - Where two or more storm drains converge
  - Where cleanouts / inspections may be required
  - Where storm drain alignment or grade changes
- **REQUIRED** — Access hole when pipe length exceeds **400 ft**.
- **RECOMMENDED (closer spacing encouraged)** — For low-slope pipes (< 1%),
  small diameter pipes (< 18"), or pipes especially subject to sediment/debris.
- **REQUIRED** — Access hole near state right-of-way boundary when
  state-maintained system connects to a local / federal / private system.
- **REQUIRED** — Outside diameter of all pipes entering access hole / inlet shall
  fit between faces of the walls.
- **REQUIRED** — Minimum **6" structural leg width** between adjacent pipe
  openings (same 6" as §5.2.3).
- **REQUIRED** — Channeled half-benching inverts shall be provided for any
  structure with two or more pipe connections (see Figs 5-12 through 5-14, §5.7).

**§5.3.7 Bend Structures (p.5-22 to 5-23)**
- **REQUIRED** — Bend structure on all storm drains ≥ 30" diameter where the
  bend length (Eq. 5.15) is > 5 ft.
- **REQUIRED** — Minimum radius of bend = 2.5 × pipe diameter.
- **REQUIRED** — Bend structures shall include an access hole where, in
  engineering judgment, physical access is needed for maintenance.

**§5.4.1.A Beginning Elevation — HGL (p.5-23)**
- **REQUIRED** — HGL calculations recorded on Figure 5-17 or approved
  substitute.
- **REQUIRED (free outfall)** — Begin HGL at outfall with elevation = **pipe crown**.
- **REQUIRED (no free outfall)** — Begin HGL at estimated or computed tailwater
  elevation.
- **REQUIRED (discharge into existing system)** — Use either (a) extend HGL
  computation through existing system, or (b) use grate/manhole cover elevation
  of the highest existing structure that will flood away from SHA roadway as the
  HGL starting elevation.

**§5.4.1.B Pipe and Structure Losses (opening, p.5-23 to 5-24)**
- Hf computation precedes structure loss computation: compute H_f = S_f · L,
  add to E_1 to get E_2, then compute structure loss H_b (Eq. 5.19, Part 4).

---

## Tricky Points

- **Minimum pipe size rule has three tiers**, not two: 15" only between first two
  structures (longitudinal), 18" thereafter (longitudinal), and transverse sizing
  depends on pipe length (18" ≤ 60 ft, 24" > 60 ft). Fig 5-5 is required visual
  context.
- **Outfall stability design storm is 10-year, not the system design storm**
  (unless the outfall is also an SWM spillway, in which case it is max of design
  storm or 10-yr). This is distinct from the 25-yr / 100-yr HGL check criteria
  in §5.3.1.
- **Access-hole 400 ft maximum spacing** is a hard REQUIRED limit (word "must"
  is used); closer spacing is "encouraged" (RECOMMENDED) for low-slope / small
  diameter / debris-prone lines.
- **Bend structure 30" diameter threshold + 5 ft bend length threshold are
  BOTH required** (joint condition); a bend of 4 ft on a 36" pipe does not
  require a bend structure. Compute L with Eq. 5.15 first.
- **Eq. 5.18 is not labeled "Manning's equation" in the manual** but it is
  Manning's solved for S. Make this clear so readers do not treat it as a
  different formula from HDM Ch.3 §3.7 or HDM §4.9.
- **Desirable min velocity (3.0 fps) vs required min velocity (2.5 fps)** — the
  2.5 fps number is in §5.2.5.B (Part 1); §5.3.4.B here says 3.0 fps is
  "desirable minimum." Reconcile both in the summary.

## Cross-Manual Notes

- HDM §4.9.4 — Pipe cover requirements (Fig 4-8).
- HDM §4.10 — Pipe culvert service life computation (50-yr min).
- HDM Table 4-13 — Manning's n values for pipes (concrete 0.013, CMP 0.024,
  etc.) used in Eq. 5.18.
- HDM §4.8 — Outfall / dissipator design for storm drain segments that function
  as culvert outlets.
- HDM §4.15 — Hydraulic design reference (invoked by §5.3.4.B).
- HDM §5.7 — Figures 5-12 to 5-14 (benching methods, square/round channelization)
  for half-benching required by §5.3.6.
- HEC-22 (FHWA 2009 / 2024) — Chapter 7 Energy Losses; Eq. 5.18 is Manning's
  equation in the storm drain context.
- SWM §8.3–8.4 — PGCo storm drain Manning's / pipe sizing parallels; flag SWM's
  minimum velocity (typically 2 fps per PGCo practice) if different from HDM's
  2.5 fps.

## Word Budget

Target contribution: ~800 words toward `hdm/ch05c_pipes_access_bends.md`
(most of its content) plus ~400 words seeding the §5.4.1 opening of
`hdm/ch05d_hgl_analysis_roadway.md`. Part 4 spec completes §5.4 and §5.5.
