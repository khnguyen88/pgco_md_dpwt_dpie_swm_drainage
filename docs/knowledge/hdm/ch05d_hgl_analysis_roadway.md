# HDM Ch.5 — Hydraulic Gradient Analysis & Roadway Geometrics
**Source:** `docs/manuals/MDOTSHADrainageManual.pdf`
**Pages:** 5-23 to 5-30 (PDF pages 161–168)

## Overview
This slice covers §5.4 Analysis (§5.4.1 Hydraulic Gradient Calculations) and §5.5 Roadway. The HGL procedure starts at the outfall (or tailwater), then alternates pipe friction loss (Eqs 5.17–5.18) and structure loss (Eq 5.19, Kb from Table 5-4 or the HEC-22 2009 method, Eq 5.20) moving upstream, with checks against normal depth and structure flooding elevations. §5.5 summarizes how roadway width, cross slope, profile, texture, curb/gutter and medians govern pavement drainage and spread. Calculations are recorded on Figure 5-17 (or approved substitute) [HDM §5.4.1.A, p.5-23].

Classification used below follows the manual's verb (shall/must = REQUIRED; may = ALLOWABLE; should/desirable = RECOMMENDED; avoid/not desirable = PROHIBITED), per the Ch.5 spec. Where the manual says "should" but the spec expected a stronger word, the manual's actual wording is used and the discrepancy is noted in Key Points.

---

## §5.4.1.A Beginning Elevation
- **REQUIRED** — All HGL calculations comply with §5.4 and are recorded on Figure 5-17 or an approved substitute [HDM §5.4.1.A, p.5-23].
- **RECOMMENDED** — Free outfall (new and existing systems): begin the HGL at the outfall at an elevation equal to the **pipe crown** [HDM §5.4.1.A, p.5-23].
- **RECOMMENDED** — No free outfall: begin the HGL at an estimated or (when possible) computed **tailwater elevation** [HDM §5.4.1.A, p.5-23].
- Discharge into an existing storm drain system — beginning elevation determined by either [HDM §5.4.1.A, p.5-23]:
  - **RECOMMENDED** (a) If sufficient data exist, calculate the HGL through the existing system and extend it through the proposed system (for each design storm).
  - (b) If the existing-system gradient cannot be computed, select the highest structure in the existing system that will flood **away from the SHA roadway**, assume flooding there, and begin the gradient using that grate or manhole cover elevation as the HGL elevation.

## §5.4.1.B Pipe and Structure Losses

### Procedure [HDM §5.4.1.B, p.5-23 to 5-25]
1. From beginning elevation E1 (point 1), compute friction loss Hf in the pipe from point 1 to point 2 (Eq 5.17) [Fig. 5-6, p.5-24].
2. Add Hf to E1 to get E2 = HGL at point 2 (structure A).
3. Compute structure loss Hb for structure A (Eq 5.19); depends on structure type (inlet, manhole, bend) and the angle between incoming and outgoing pipes.
4. Add Hb to the HGL to get E3, the new beginning elevation for the next upstream segment (up to structure B). Repeat for the entire system [p.5-25].

### Eq. 5.17 — Frictional Head Loss [HDM Eq. 5.17, p.5-23]
```
Hf = Sf · L
```
- Hf = frictional head loss (ft)
- Sf = frictional slope of the pipe = slope of the hydraulic grade line (ft/ft)
- L = length of pipe between structures (ft)

### Eq. 5.18 — Frictional Pipe Slope [HDM Eq. 5.18, p.5-24]
```
Sf = [ Q·n / (1.486 · A · R^(2/3)) ]²
```
- Q = rate of flow (ft³/s)
- n = Manning's roughness coefficient (see HDM Table 4-13)
- A = flow area (ft²)
- R = hydraulic radius = A / WP (ft); WP = wetted perimeter (ft)
- Sf = slope of the hydraulic grade line (ft/ft)
- This is Manning's equation rewritten for slope [HDM §5.4.1.B, p.5-23]. (The manual's variable list for Eq 5.18 defines Q, n, R, Sf; A is used in the equation and defined through R = A/WP.)

### Eq. 5.19 — Structure Head Loss [HDM Eq. 5.19, p.5-24]
```
Hb = Kb · ( Vf² / (2g) )
```
- Hb = head loss across the structure (ft)
- Kb = head loss coefficient (Table 5-4, §5.7; by structure type and angle between pipes)
- Vf = frictional velocity in the **outlet pipe** (ft/s) — "the velocity for the given q and d = ho"
- g = 32.2 ft/s²
- **ALLOWABLE** — Loss may alternatively be read from the appropriate chart [HDM §5.4.1.B, p.5-24] (head loss charts are in §5.7 design aids; see `ch05e_design_aids_kb_table.md`).
- The structure loss at a **field connection** is the same as for a manhole [HDM §5.4.1.B, p.5-24].

### Top-of-System Rule [HDM §5.4.1.B, p.5-25]
- **REQUIRED** — The last structure at the top of a closed system (i.e., an inlet) **shall be treated as a headwall**; headwater is computed as outlined for open culverts (Ch.4) with tailwater equal to the hydraulic gradient in the previous structure.

### HEC-22 Manhole Loss Method (option) [HDM §5.4.1.B, p.5-25 to 5-26]
- **ALLOWABLE** — HEC-22 contains a detailed manhole-loss method, included as an option in some storm drain design software [HDM §5.4.1.B, p.5-25]. Correction-factor equations were originally in the 2001 HEC-22; FHWA improved the method in the 2009 update [p.5-25].
- Fig. 5-7 (definition sketch, p.5-25): shows Ea (final calculated energy level), Eai (initial manhole energy level), Ei (outflow pipe invert-referenced term), "Additional Losses", "Entrance Losses", and the EGL.

```
Kb = Ko · CD · Cd · CQ · Cp · CB        [HDM Eq. 5.20, p.5-25]
```
- Kb = adjusted loss coefficient
- Ko = initial head loss coefficient based on relative manhole size
- CD = correction factor for pipe diameter (**pressure flow only**)
- Cd = correction factor for flow depth (**non-pressure flow only**)
- CQ = correction factor for relative flow (the manual's variable list labels this "i"; the equation body uses CQ — apparent labeling inconsistency in the manual)
- Cp = correction factor for plunging flow
- CB = correction factor for benching
- Eq 5.20 defines the coefficient only; the correction-factor equations themselves are not reproduced in the HDM (see HEC-22).

Three fundamental steps [HDM §5.4.1.B, p.5-26]:
| Step | Action |
|------|--------|
| 1 | Determine initial manhole energy level (Eai) from inlet-control (weir and orifice) or outlet-control (partial and full flow) equations |
| 2 | Adjust for benching, inflow angle(s), and plunging flows to compute the final energy level (Ea) |
| 3 | Calculate exit loss from each inflow pipe and estimate the EGL, used to continue calculations upstream |

## §5.4.1.C Junctions (Controlling Angle)
Applies when two pipes feed one structure (Fig. 5-8: Pipe 1/Q1 and Pipe 2/Q2 entering, Pipe 3/Q3 outflow; θ1 and θ2 measured against the outflow pipe) [HDM §5.4.1.C, p.5-26]. Using the **10-year storm** flow data from Figure 5-16:
1. Determine V1/3 = friction velocity of Q1 in pipe 3.
2. Determine V2/3 = friction velocity of Q2 in pipe 3.
3. With V1/3 and θ1, determine structure loss Lθ1.
4. With V2/3 and θ2, determine structure loss Lθ2.
5. If Lθ2 is greater, θ1 is the controlling angle θc; if Lθ1 is greater, θ2 is the controlling angle θc [p.5-26].
6. Determine the friction velocity of Q3 in pipe 3 and use θc to determine Hb for the structure [p.5-26].

Note: as printed, the controlling angle is the angle of the pipe with the **smaller** candidate loss (the opposite pipe's angle when its loss is greater). See Key Points.

## §5.4.1.D General Limitations [HDM §5.4.1.D, p.5-26 to 5-27]
- **REQUIRED** (designer "must have available") — A system profile, or a list of invert elevations and structure flooding elevations, against which each computed HGL elevation is checked [p.5-26].
- **RECOMMENDED** — After computing friction loss in a pipe section and the HGL at its upstream end, also compute the **normal depth elevation** (normal depth + invert elevation) at that point; normal depth applies when the pipe flows less than full (not under pressure), where the HGL equals the water surface [p.5-26 to 5-27].
- **REQUIRED** — If the computed HGL elevation is lower than the normal depth elevation, the gradient **must be adjusted** to the normal depth elevation [p.5-27].
- **RECOMMENDED** — Each time a structure loss is added, compare the resulting HGL elevation with the structure's flooding elevation [p.5-27].
- **ALLOWABLE** — Structures without surface access cannot flood and need not be checked [p.5-27].
- When the gradient exceeds prescribed limits, two practical measures reduce HGL elevation without changing alignment and/or structure type [p.5-27]:
  1. Lower the entire system, or, if one pipe section flows at normal depth, lower the section of the system above that pipe.
  2. Increase capacity of the pipe below the flooding structure by increasing size and/or decreasing roughness coefficient, or, when insufficient, by using multiple pipes.

---

## §5.5 Roadway

### §5.5.1 Introduction [HDM §5.5.1, p.5-27]
- Discusses roadway geometrics as they affect pavement drainage; draws on AASHTO *A Policy on Geometric Design of Highways and Streets* (2018, "Green Book").
- Not covered: bridge decks; roadside channels (see HDM Ch.3); fill slopes (see AASHTO Green Book).
- Features affecting gutter, inlet and pavement drainage: roadway width and cross slope; vertical alignment; pavement texture; curb and gutter sections; presence of median barriers.
- Pavement width, cross slope, profile and texture control time for stormwater to reach the gutter; gutter cross section and longitudinal slope control the flow the gutter can carry.

### §5.5.2 Roadway Cross Section [HDM §5.5.2, p.5-28]
- **Width (A):** The wider the roadway (traveled way plus shoulder/curb offset), the more water the curb and gutter must accommodate.
- **ALLOWABLE** — Cross slope may be increased to **2.5%** in areas of intense rainfall [p.5-28].
- **PROHIBITED (not desirable)** — Cross slope steeper than **2%** on pavements with a central crown line [p.5-28]. (AASHTO: 2% has little effect on steering effort or friction demand.)
- **RECOMMENDED** — Where 3 or more lanes slope the same direction: pitch the two lanes adjacent to the crown at normal slope; increase each successive lane pair (or portion) outward by approx. **0.5% to 1%** [p.5-28].
- **RECOMMENDED** (limit) — Where 3 or more lanes are provided in each direction, maximum pavement cross slope **limited to 4%** [p.5-28].
- **RECOMMENDED** — Provide a break in cross slope at **2 lanes**, with **3 lanes** the upper limit [p.5-28].
- **ALLOWABLE (not widely encouraged)** — Inside lanes sloped toward the median; not to be used unless four continuous lanes or a physical roadway-elevation constraint exists (inside lanes carry high-speed traffic and allowable water depth is lower) [p.5-28].
- **PROHIBITED (should not)** — Draining median areas across traveled lanes [p.5-28].
- **RECOMMENDED** — Minimize number and length of flat pavement sections in cross-slope transitions; consider increasing cross slopes in sag and crest vertical curves and in sections of flat longitudinal grade [p.5-28].
- Depressed gutter sections (where curbs are used) can increase gutter capacity and reduce pavement spread [p.5-28].

### §5.5.3 Vertical Alignment

| Item | Value | Classification | Cite |
|------|-------|----------------|------|
| Longitudinal gutter grade, curbed pavement — desirable | >= 0.5% | RECOMMENDED | [HDM §5.5.3.A, p.5-28] |
| Longitudinal gutter grade, curbed pavement — absolute minimum | 0.3% | Absolute minimum (firm; no "shall" used) | [HDM §5.5.3.A, p.5-28] |
| Sag curve: longitudinal slope at two points 50 ft from bottom | >= 0.3% | RECOMMENDED ("should be sufficiently sharp") | [HDM §5.5.3.B, p.5-29] |
| Sag curve max K (drainage maximum) | 167 | Result of the 0.3%-at-50-ft criterion | [HDM §5.5.3.B, p.5-29] |
| Crest curve max K — curbed roadways or where concrete barrier used | 167 | RECOMMENDED ("good design practice") | [HDM §5.5.3.C, p.5-29] |

- **A. Longitudinal Slope [p.5-28]:** Minimum gradient matters more for curbed than uncurbed pavement due to spread against the curb. Flat gradients on uncurbed pavement can cause spread problems if vegetation builds up along the edge. **ALLOWABLE** — Minimum grades may be maintained in very flat terrain by a **rolling profile**.
- **B. Sag Vertical Curves [p.5-29]:** On curbed facilities, design the sag to provide 0.3% longitudinal slope at the two points 50 ft from the bottom, which yields max K = 167 ("drainage maximum"). **PROHIBITED (should not)** — Locate the bottom of the vertical curve in the crosswalk of pedestrian paths.
- **C. Crest Vertical Curves [p.5-29]:** Drainage is less critical than at sags; design to max K = 167 for curbed roadways or where concrete barrier is used.
- **D. Pavement Texture [p.5-29]:** Hydraulics engineer has little control over pavement type/texture, but macrotexture provides a channel for water to escape the tire/pavement interface, reducing hydroplaning potential. High macrotexture is achieved by tining new concrete while plastic; re-texturing existing concrete by grooving and cold milling. Longitudinal and transverse grooving are both effective; transverse grooving speeds surface runoff (less wet pavement time); combined longitudinal + transverse grooving gives the most adequate drainage for high-speed conditions.
- **E. Curb and Gutter [p.5-29 to 5-30]:**
  - Curbing at the outside pavement edge is normal practice for low-speed (<= 45 mph) urban highway facilities. Purposes: contain runoff within the roadway and away from adjacent property; prevent erosion; delineate pavement; enable access control and orderly property development.
  - **ALLOWABLE** — Curbs may be barrier or mountable (typically concrete; bituminous occasionally). Barrier curb height **6 to 10 in**; mountable curb **< 6 in** with rounded or plane-sloping faces; gutter widths **1 to 3 ft** [p.5-29].
  - Curb and gutter forms a triangular channel that conveys less-than-design flows without interrupting traffic. At design flow, water spreads over the gutter, parking lanes/shoulders and part of the traveled surface; this spread width is the primary design criterion (see §5.3.2 allowable spread, `ch05a_overview_design_spread.md`) [p.5-29 to 5-30].
  - **RECOMMENDED** ("desirable") — Where practicable, intercept runoff from cut slopes and other areas draining toward the roadway before it reaches the highway, to limit sediment/debris deposition and gutter flow [p.5-30].
- **F. Medians [p.5-30]:** Preferable to slope median areas and inside shoulders to a center depression to prevent median drainage crossing the pavement. For non-depressed medians:
  - **Flush medians** — **RECOMMENDED** ("should be"): either slightly crowned (avoid ponding) or slightly depressed with median drains (avoid carrying all surface drainage across travel lanes).
  - **Curbed medians** — raised medians most common on lower-speed (<= 45 mph) urban arterials; roadway typically crowned to send part of pavement drainage outward and part to the median, which then requires a collection and conveyance system.
  - **Median barriers** — used on narrow medians on high-speed facilities (e.g., Interstates). **REQUIRED** ("it is necessary") — provide inlets, especially on superelevated horizontal curves, and connecting storm drains to collect water accumulating against the barrier.

---

## Allowable / Required / Prohibited Summary
**REQUIRED**
- HGL calculations comply with §5.4 and are recorded on Figure 5-17 or approved substitute [p.5-23].
- Top structure of a closed system treated as a headwall; tailwater = HGL in previous structure [p.5-25].
- Designer has a profile or invert + flooding elevation list to check each HGL point [p.5-26].
- HGL adjusted up to normal depth elevation when computed HGL is lower [p.5-27].
- Inlets and connecting storm drains where median barriers are used [p.5-30].
- Junction controlling-angle procedure uses 10-year flow data from Figure 5-16 [p.5-26].

**RECOMMENDED**
- Start HGL at pipe crown for free outfall; at estimated/computed tailwater otherwise [p.5-23].
- Compute normal depth elevation at each HGL point; compare each post-structure HGL to flooding elevation [p.5-26 to 5-27].
- Gutter grade >= 0.5% on curbed pavement [p.5-28]; sag 0.3% at 50 ft from bottom / K <= 167 [p.5-29]; crest K <= 167 on curbed/barrier roadways [p.5-29].
- Successive lane-pair cross slope increase 0.5–1%; 4% cap for 3+ lanes per direction; cross-slope break at 2 lanes (3 max) [p.5-28].
- Flush medians slightly crowned or slightly depressed with median drains [p.5-30].

**ALLOWABLE**
- HEC-22 (2009) detailed manhole loss method in lieu of Table 5-4 [p.5-25].
- Chart determination of structure loss; field-connection loss = manhole loss [p.5-24].
- Cross slope up to 2.5% in intense-rainfall areas [p.5-28]; rolling profile to hold minimum grades [p.5-28].
- Barrier curb 6–10 in, mountable < 6 in, gutter 1–3 ft [p.5-29].
- No flooding check for structures without surface access [p.5-27].

**PROHIBITED / NOT DESIRABLE**
- Cross slope > 2% on pavement with central crown (not desirable) [p.5-28].
- Draining median areas across traveled lanes [p.5-28].
- Bottom of vertical curve located in a pedestrian crosswalk [p.5-29].

**Absolute minimum:** longitudinal gutter grade 0.3% on curbed pavement [p.5-28].

## Cross-Manual Notes
- HEC-22 (FHWA-NHI-10-009, 2009) — source of the Eq 5.20 correction factors and 3-step manhole method; the 4th Edition (FHWA-HIF-24-006, 2024) in this repo (`docs/knowledge/hec22_ref.md`) updates energy-loss methodology, so verify method differences before reusing the 2009 factors.
- HDM Ch.4 (culverts) — headwater computation for the top-of-system headwall treatment; Table 4-13 for Manning's n in Eq 5.18.
- HDM §5.3.2 / Table 5-1 — allowable spread and design criteria; Figure 5-16 (storm sewer design form, 10-year flows) and Figure 5-17 (HGL form) are in §5.7 (`ch05e_design_aids_kb_table.md`); Table 5-4 Kb values and Figs 5-9 to 5-11 head loss charts are there too.
- HDM Ch.3 — roadside channels (excluded from §5.5).
- AASHTO Green Book (2018) — origin of cross slope guidance; K = 167 is a drainage-based criterion, distinct from sight-distance K values.
- PGCo SWM Ch.8 — compare PGCo storm drain HGL procedure and loss coefficients when a PGCo-maintained system is involved.

## Key Points / Notes
- Eq 5.19 uses the velocity in the **outlet** pipe (Vf at d = ho), not the upstream pipe.
- Eq 5.20 only defines Kb; the head loss is still Hb = Kb·Vf²/2g (Eq 5.19). The variable list's "i" is a labeling inconsistency for CQ.
- Wording check against the spec: the printed manual uses "should" (not "shall") for starting the HGL at the crown/tailwater, for the normal-depth and flooding-elevation comparisons, and for the sag/crest K and 0.3%-at-50-ft criteria; these are classed RECOMMENDED here per the manual's verbs. The only "must" items are Figure 5-17 documentation, adjusting HGL to normal depth, and having profile/invert data. Design reviewers should confirm with MDOT SHA whether any are treated as mandatory in practice.
- Controlling-angle rule as printed: "If Lθ2 is greater, θ1 is the controlling angle θc; if Lθ1 is greater, θ2 is the controlling angle θc" — the angle of the pipe with the smaller candidate loss controls. This differs from a spec reading that the larger loss's angle governs; the text above follows the manual page 5-26 exactly. Verify against the original PDF if this matters for a design.
- Eqs 5.15 (bend length) and 5.16 (tangent length) appear on p.5-22, with their variable list continuing at the top of p.5-23 (L, Δ, R, T); they are summarized in `ch05c_pipes_access_bends.md`. Bend structures shall include an access hole where, in the designer's judgment, physical access is needed for maintenance [HDM §5.3.7, p.5-23].
- The HGL check should be run for each design storm (see §5.3.1 for 25-year/100-year criteria in `ch05a_overview_design_spread.md`); the junction procedure specifically uses the 10-year flows.
- Flag: NPDES, FEMA floodplain, and Critical Area triggers are not addressed in this slice.
