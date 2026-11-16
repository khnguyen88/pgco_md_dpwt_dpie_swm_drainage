# HDM Ch.5 Part 4 Spec — HGL Structure Losses (Kb Eqs), HEC-22 Manhole Method, Junctions, Roadway Geometrics

**PDF pages:** 163–168 | **Manual pages:** 5-25 to 5-30
**Output file this feeds:** `hdm/ch05d_hgl_analysis_roadway.md`
**One-line description:** Structure head loss equation (Eq. 5.19) using Kb from
Table 5-4, the HEC-22 (2009) manhole-loss alternative method (Eq. 5.20 defining
the adjusted loss coefficient with six correction factors), the pipe-junction
controlling-angle procedure, HGL general limitations, and all §5.5 Roadway
geometrics (cross slope, vertical alignment, pavement texture, curb and gutter,
medians).

---

## Section List

- §5.4.1 Hydraulic Gradient Calculations (continued from Part 3)
  - B. Pipe and Structure Losses — Eq 5.19 (p.5-24, header was on p.5-23 in Part 3)
  - Manhole Losses (HEC-22 Method) — Eq 5.20, Fig 5-7 (p.5-25)
    - Step 1 initial E_ai, Step 2 adjust for benching/plunging, Step 3 exit loss
  - C. Junctions — pipe-junction controlling angle, Fig 5-8 (p.5-26)
  - D. General Limitations — normal depth check, flooding-elevation check,
    two remedies (p.5-26 to 5-27)
- §5.5 Roadway
  - §5.5.1 Introduction (p.5-27)
  - §5.5.2 Roadway Cross Section
    - A. Width (p.5-28)
    - B. Cross Slope (p.5-28)
  - §5.5.3 Vertical Alignment
    - A. Longitudinal Slope (p.5-28)
    - B. Sag Vertical Curves (p.5-29)
    - C. Crest Vertical Curves (p.5-29)
    - D. Pavement Texture (p.5-29)
    - E. Curb and Gutter (p.5-29 to 5-30)
    - F. Medians — Flush, Curbed, Median Barriers (p.5-30)

---

## Equations

### Eq. 5.19 — Structure Head Loss [p.5-24]
```
H_b = K_b · (V_f² / (2 g))
```
- H_b = head loss across structure (ft)
- K_b = head loss coefficient from Table 5-4 (§5.7, Part 5) based on structure
  type (Inlet, Manhole, Bend) and angle between incoming and outgoing pipes
- V_f = frictional velocity in outlet pipe (ft/s) — the velocity for given Q
  and d = h_o
- g = 32.2 ft/s²
- Note: H_b may also be read from Figures 5-9 (inlets), 5-10 (manholes),
  5-11 (bends/elbows) — see Part 5. Loss at a field connection = loss for a
  manhole.

### Eq. 5.20 — HEC-22 Manhole Loss Coefficient [p.5-25]
```
K_b = K_o · C_D · C_d · C_Q · C_p · C_B
```
- K_b = adjusted (final) loss coefficient
- K_o = initial head loss coefficient based on relative manhole size
- C_D = correction factor for pipe diameter (pressure flow only)
- C_d = correction factor for flow depth (non-pressure flow only)
- C_Q = correction factor for relative flow
- C_p = correction factor for plunging flow
- C_B = correction factor for benching
- Note: The manual's equation body prints "C_D C_d C_Q C_p C_B" but the
  variable-definition list also includes "i = correction factor for relative
  flow" — this appears to be a cross-reference to C_Q; preserve both labels when
  transcribing. The correction-factor equations themselves are in HEC-22 2009
  (FHWA-NHI-10-009); do not re-derive them in the summary.

### HEC-22 2009 Procedure (Three Steps) [p.5-26]
- **Step 1** — Determine initial manhole energy level E_ai from inlet-control
  (weir/orifice) or outlet-control (partial/full) equations.
- **Step 2** — Adjust E_ai for benching, inflow angles, and plunging flows to
  compute E_a.
- **Step 3** — Calculate exit loss from each inflow pipe and estimate EGL for
  continuing upstream.

---

## Figures

- **Fig 5-6 Pipe and Structure Losses** [p.5-24; carried over from Part 3] — HGL
  profile; H_b added to E_2 to get E_3 which is new starting elevation for next
  segment.
- **Fig 5-7 Definition Sketch for HEC-22 (2009) Manhole Loss Method** [p.5-25]
  — shows E_a (final), E_ai (initial), E_i (invert of outflow pipe), additional
  losses, entrance losses, EGL.
- **Fig 5-8 Pipe Junctions** [p.5-26] — plan view of two inflow pipes (Q_1, Q_2)
  entering a structure with outflow pipe Q_3; angles θ_1 and θ_2 defined
  relative to pipe 3; used for controlling-angle selection.

---

## Tables

Table 5-4 Kb Values is referenced here but reproduced verbatim in Part 5 (§5.7).

---

## Numeric Limits / Requirements Checklist

**§5.4.1.B Pipe and Structure Losses — continued (p.5-24 to 5-25)**
- **REQUIRED** — Compute H_b per Eq. 5.19 for each structure; K_b per Table 5-4
  by structure type and angle.
- **ALLOWABLE** — Loss at field connection = loss for a manhole (equivalence
  rule).
- **REQUIRED** — Top structure of a closed system (e.g., terminal inlet) shall
  be treated as a headwall; compute headwater as for open culvert with tailwater
  = HGL in previous structure.
- **ALLOWABLE** — Use HEC-22 (2009) detailed manhole-loss method in lieu of
  Table 5-4 / Eq. 5.19 (some storm drain design software uses this).

**§5.4.1.C Junctions (p.5-26)**
Controlling-angle procedure for two inflow pipes converging at a structure:
- Determine V_{1/3} = friction velocity of Q_1 in outflow pipe 3.
- Determine V_{2/3} = friction velocity of Q_2 in outflow pipe 3.
- For angle θ_1 with V_{1/3}: compute candidate structure loss L_θ_1.
- For angle θ_2 with V_{2/3}: compute candidate structure loss L_θ_2.
- **REQUIRED** — If L_θ_2 > L_θ_1, controlling angle θ_c = θ_2;
  if L_θ_1 > L_θ_2, controlling angle θ_c = θ_1.
- Use θ_c with V (friction velocity of Q_3 in pipe 3) and Table 5-4 Kb to get
  H_b for the junction structure.
- **REQUIRED** — Flow data for the controlling-angle procedure is from the
  10-year storm (Figure 5-16 tabulation).

**§5.4.1.D General Limitations (p.5-26 to 5-27)**
- **REQUIRED** — Designer must have system profile or list of invert elevations
  + flooding elevations to check each HGL point.
- **REQUIRED** — At each HGL point upstream of a friction loss, compare the
  computed HGL to the **normal depth elevation**; if HGL < normal depth
  elevation, adjust HGL up to the normal depth.
- **REQUIRED** — After each structure loss, compare HGL to the structure
  flooding elevation. If exceeded, remediation (one of two):
  1. Lower the entire system (or at minimum lower the pipe section above any
     pipe flowing at normal depth).
  2. Increase pipe capacity below the flooding structure (increase size and/or
     reduce n; use multiple pipes if needed).
- **ALLOWABLE** — Structures without surface access need not be checked for
  flooding.

**§5.5 Roadway — §5.5.2 Cross Section (p.5-28)**
- **ALLOWABLE** — Pavement cross slope normally ≤ 2%; up to 2.5% in intense
  rainfall areas; max 4% for 3+ lanes per direction.
- **PROHIBITED (not desirable)** — Cross slope steeper than 2% on pavement with
  central crown.
- **RECOMMENDED** — Lane-pair cross slope increase 0.5%–1% outward from crown
  for multi-lane sections; break at 2 lanes, upper limit 3 lanes before break.
- **PROHIBITED (should not)** — Draining median areas across travel lanes.

**§5.5.3 Vertical Alignment (p.5-28 to 5-30)**
- **RECOMMENDED** — Desirable longitudinal gutter grade ≥ 0.5% on curbed
  pavements.
- **REQUIRED (absolute minimum)** — Longitudinal gutter grade ≥ 0.3% on curbed
  pavements (use rolling profile in very flat terrain to maintain).
- **REQUIRED (sag vertical curve on curbed facility)** — Design to provide
  minimum longitudinal slope **0.3% at the two points 50 ft from the bottom**
  of the sag.
- **REQUIRED** — Max K value for sag vertical curve on curbed facility = **167**
  (the "drainage maximum").
- **RECOMMENDED** — Max K value for crest vertical curve = 167 on curbed
  roadways or where concrete barrier is used.
- **PROHIBITED (should not)** — Locate bottom of vertical curve in a crosswalk /
  pedestrian path.
- **ALLOWABLE** — Barrier curb heights 6–10 in; mountable curbs < 6 in;
  gutter widths 1–3 ft.
- **REQUIRED** — Flush medians either slightly crowned OR slightly depressed
  with median drains (to avoid water carrying across travel lanes).
- **REQUIRED** — Inlets and connecting storm drain where median barriers are
  used (especially on superelevated horizontal curves).

---

## Tricky Points

- **Eq. 5.19 uses V_f (frictional velocity in OUTLET pipe), not the velocity in
  the upstream pipe.** Preserve this detail: frictional velocity = velocity
  computed for given Q at depth d = h_o (hydraulic depth at outlet).
- **Eq. 5.20 is a Kb-DEFINITION equation, not a head-loss equation.** The six
  correction factors replace Table 5-4's lookup for the HEC-22 (2009) detailed
  method. The underlying H_b formula is still Eq. 5.19 once K_b is obtained.
  In the manual's text the index letter "i" appears in the variable list but
  not in the equation body — treat it as a typo / stale reference and prefer
  C_Q.
- **Controlling-angle rule** (pipe junction): the larger of the two candidate
  structure losses determines θ_c. This is the OPPOSITE of what intuition might
  suggest (bigger flow does not always govern); the angle-weighted loss does.
- **Normal depth floor on HGL** — a critical HGL rule: HGL can never drop below
  the normal depth line. If the friction computation gives a lower elevation,
  snap it up to normal depth before proceeding.
- **K = 167 "drainage maximum"** for sag vertical curves is separate from
  AASHTO Green Book sight-distance K. Be explicit that this is a drainage
  constraint, not a safety constraint.
- **0.3% at 50 ft from sag bottom** is the operational definition behind the
  K = 167 limit; include both forms so field engineers can check either way.
- Section 5.5.2 "max cross slope 4% for 3+ lanes per direction" — this is a
  CEILING; standard practice is still 2%.

## Cross-Manual Notes

- HEC-22 2009 (FHWA-NHI-10-009) Ch. 7 — origin of Eq. 5.20 correction factors
  (C_D, C_d, C_Q, C_p, C_B); detailed procedure steps.
- HEC-22 2024 (4th ed., FHWA-HIF-24-006) Ch. 7 — updated manhole loss method;
  audit should flag differences from 2009 edition if the summary needs to
  reference the newer manual.
- AASHTO Policy on Geometric Design of Highways and Streets, 7th ed., 2018
  (Green Book) — §5.5 references for cross slope, curb height, lane geometry.
  The K = 167 drainage maximum is MDOT SHA specific, not Green Book.
- HDM §5.3.6 — reiterates half-benching requirement (Fig 5-12 "c. Half
  Benching"); the HEC-22 benching correction factor C_B in Eq. 5.20 depends on
  which benching method per Fig 5-12.
- HDM §4.7 — culvert inlet-control / outlet-control equations invoked by Step 1
  of the HEC-22 manhole method for terminal structures.
- SWM Ch.8 — PGCo storm drain HGL procedure (if PGCo uses an AASHTO-style Kb
  table, flag any differences).

## Word Budget

Target contribution: ~1,400 words toward `hdm/ch05d_hgl_analysis_roadway.md`
(plus ~400 words seeded from Part 3 for the §5.4 opening). Compress §5.5
Roadway subsection into bullet form — most content is geometric guidance not
unique to drainage design.
