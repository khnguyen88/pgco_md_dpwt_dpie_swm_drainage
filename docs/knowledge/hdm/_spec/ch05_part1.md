# HDM Ch.5 Part 1 Spec — Overview, General Considerations, Design Frequency & Spread

**PDF pages:** 139–148 | **Manual pages:** 5-1 to 5-10
**Output file this feeds:** `hdm/ch05a_overview_design_spread.md`
**One-line description:** Storm drain system overview, definitions, layout and
general considerations; design frequency criteria and Table 5-1 design spread
restrictions (the core ALLOWABLE vs REQUIRED matrix that drives inlet sizing).

---

## Section List (verify all appear in output)

- §5.1 Overview
  - §5.1.1 Introduction (p.5-1)
  - §5.1.2 Consequences of Inadequate Drainage (p.5-1)
  - §5.1.3 General Design Guidelines (p.5-1 to 5-2)
  - §5.1.4 Definitions (p.5-2 to 5-3) — Bypass, Combination Inlet, Crown, Curb
    Opening, Drop Inlet, Equivalent Cross Slope, Flanking Inlets, Frontal Flow,
    Side-Flow Interception, Grate Inlet, Grate Perimeter, Gutter, Hydraulic Grade
    Line, Inlet Efficiency, Invert, Lateral Line, Positive Drainage, Pressure Head,
    Sag Point / Major Sag Point, Slotted Drain/Trench Drain, Storm Drain,
    Splash-Over, Spread, Sump Inlet, Trunk Line, Velocity Head
- §5.2 General Considerations (p.5-3)
  - §5.2.1 Bridge Decks (p.5-3)
  - §5.2.2 Hydrology — Rational Method, min Tc = 5 min (p.5-4)
  - §5.2.3 Storm Drain System Layout (p.5-4)
  - §5.2.4 Inlets (general placement rules, bike safety, flanking) (p.5-4 to 5-5)
  - §5.2.5 Storm Drain Conduit — A. Materials, B. Min slope, C. Max slope,
    D. Invert drop, E. Alignment / radius, F. Extension of existing pipes
    (p.5-5 to 5-7)
  - §5.2.6 Culverts (p.5-7)
  - §5.2.7 Roadside Channels and Ditches (p.5-7)
  - §5.2.8 Median Drainage (p.5-7)
  - §5.2.9 Flood Hazard (p.5-8)
  - §5.2.10 Hydroplaning (p.5-8)
  - §5.2.11 Access (p.5-8 to 5-9)
  - §5.2.12 Utilities (p.5-9)
  - §5.2.13 Noise Barriers (p.5-9)
- §5.3 Design Criteria (intro) (p.5-9)
  - §5.3.1 Design Frequency (p.5-9)
  - §5.3.2 Design Spread + Table 5-1 (p.5-10)

---

## Equations

None in this range. (Equations 5.1 onward begin on p.5-13 — covered in Part 2.)
Only the implicit formulas used by reference: Rational Method `Q = CiA` from
HDM §2.7; Manning's full-flow pipe capacity from HDM §4.9 / Table 4-13.

---

## Tables (verbatim required)

- **Table 5-1: Criteria for Inlet Design** (p.5-10) — reproduce verbatim.
  Columns: Condition | Design Speed | Design Storm | Additional Design Spread
  Restrictions. Row groups: Interstate, Principal Arterial, Minor Arterial /
  Collector, Local. Include all 4 notes verbatim (note 1 max spread 8 ft; note 2
  min rainfall intensity 3 in/hr; note 3 no encroachment on interstate travel
  lanes; note 4 bike-lane spread inclusion).

---

## Numeric Limits / Requirements Checklist

Classify each with REQUIRED / ALLOWABLE / PROHIBITED / RECOMMENDED per README
convention.

**§5.2.2 Hydrology (p.5-4)**
- **REQUIRED** — Design storm drain systems using the Rational Method.
- **REQUIRED** — Minimum Tc to each inlet = 5 minutes.
- **REQUIRED** — Systems with detention, pumping, or complex storm require a
  runoff hydrograph.

**§5.2.3 Layout (p.5-4 to 5-5)**
- **PROHIBITED** — Pipes shall not decrease in size progressing downstream
  (exception: connection to existing smaller pipe at project extents, with HHD
  approval).
- **REQUIRED** — Minimum concrete leg between pipe openings in structure wall: 6".
- **ALLOWABLE** — Dual trunk lines along each side of roadway when lateral
  crossings are difficult/costly.
- **PROHIBITED (discouraged)** — Central trunk lines (down center of roadway).

**§5.2.4 Inlets (p.5-4 to 5-5)**
- **REQUIRED (preferred)** — Curb opening inlets on closed-section roadways;
  alternative types require HHD approval.
- **REQUIRED** — Inlet depression / gutter pan depression at all curb opening
  inlets unless directed otherwise.
- **PROHIBITED** — Grate inlets on bicycle-forward facilities (cycle tracks,
  bike lanes); all grate inlets shall be bicycle safe where bicycle travel is
  allowed.
- **RECOMMENDED** — At sag, use curb inlets over grate inlets due to debris;
  if grate at sag is used, assume 50% clogged and size accordingly.
- **REQUIRED** — Flanking inlets at sump locations where ponding may occur due to
  clogging: at least one, ~0.2 ft above the low point in the sag.
- **REQUIRED** — Inlets upgrade of public road connections, commercial entrances,
  bridges to avoid icing.
- **REQUIRED** — Inlets in superelevation transitions 50–100 ft upgrade of the
  0% cross slope section.

**§5.2.5 Storm Drain Conduit (p.5-5 to 5-7)**
- **REQUIRED** — Full-flow velocity ≥ 2.5 fps (minimum).
- **RECOMMENDED** — Desirable minimum full-flow velocity = 3 fps (reiterated in
  §5.3.4.B, p.5-21).
- **REQUIRED** — Minimum longitudinal pipe slope 0.5%; slopes < 0.5% require HHD
  approval.
- **PROHIBITED (should avoid)** — Uniform-flow velocities > 10 fps (abrasion).
- **RECOMMENDED (not preferred)** — Slopes > 20% with smooth-exterior pipe (RCP,
  CPP-D); if used, anchor blocks every other joint minimum.
- **ALLOWABLE** — Corrugated pipe (CPP-S, CPDP, PPWP, CMP) preferred on steep
  slopes; CMP not allowed with abrasive bed load or pH/resistivity outside
  §4.9.3 ranges.
- **REQUIRED** — Step-down manhole protection (drip stone landings) when invert
  drop ≥ 6 ft and any of: abrasive flow, continuous live flow for several days,
  mains ≥ 48" diameter (or hydraulic opening ≥ 12 sf for non-circular).
- **REQUIRED** — Standard invert drop across equal-size pipes = 0.2 ft.
- **REQUIRED** — Where pipe size increases across a structure, match inside
  crown elevations (invert drop equals pipe-size difference).
- **ALLOWABLE (design exception)** — Pipe on radius; concrete only; min radius
  manufacturer-dependent on spigot/tongue length + joint length.
- **PROHIBITED** — Field connection elbows.
- **ALLOWABLE (design exception)** — Radius pipe only when structures are
  "impossible or extremely impractical"; requires HHD Chief approval.

**§5.2.11 Access (p.5-8 to 5-9)**
- **RECOMMENDED (avoid)** — Access holes in traffic lanes; if unavoidable, keep
  out of normal wheel path.

**§5.3.1 Design Frequency (p.5-9)**
- **REQUIRED** — Initial sizing so full-flow capacity slightly exceeds the 10-year
  flow.
- **REQUIRED** — Hydraulic gradient for 25-year storm must stay below finished
  grade.
- **REQUIRED** — Hydraulic gradient for 100-year storm must stay below top of
  curb.
- **REQUIRED** — Storm drain conveying a sag inlet designed to 50-yr spread
  (per Table 5-1) must keep the HGL below finished grade for 50-yr within the sag.
- **REQUIRED** — Where storm drain segment is a culvert (per §5.2.6), the
  downstream storm drain must convey the Table 4-1 culvert design storm.
- **REQUIRED** — Where a dam or SWM pond discharges into the system, the
  downstream storm drain must convey the dam/pond design discharge.

**§5.3.2 Design Spread (p.5-10)**
- **REQUIRED** — Design spread per Table 5-1 (see table above).
- **REQUIRED** — Single-lane roadways / ramps: ≥ 8 ft of travel lane unflooded
  for design conditions.
- **ALLOWABLE** — Shoulder areas used as part-time travel lanes count as travel
  lanes.
- **REQUIRED** — Maximum design spread 8 ft on ALL roadways (Note 1).
- **REQUIRED** — Minimum design rainfall intensity = 3 in/hr (Note 2).
- **PROHIBITED** — Any encroachment into interstate travel lanes (Note 3).
- **ALLOWABLE** — Spread width includes bike-lane width; designer may justify
  smaller spread considering bicycle depth/volume (Note 4).

---

## Tricky Points

- The chapter uses "Access Hole" and "Manhole" interchangeably (§5.2.11,
  reiterated in §5.3.6). Keep both terms searchable in the summary.
- §5.3.1 "closed systems shall be sized initially so full flow capacity is
  slightly greater than 10-year flow" is the sizing anchor; the 25-yr and 100-yr
  are HGL check criteria, not sizing criteria.
- Table 5-1's "Sag Point / All design speed" rows use design storm 50-yr
  (Interstate, Principal Arterial), 25-yr (Minor Arterial/Collector), and 10-yr
  (Local) — this is the main ALLOWABLE vs REQUIRED surprise relative to
  on-grade (which is 10-yr except Local = 5-yr).
- Design spread for Interstate = "Shoulder Width" (not fractional travel lane).
  Keep this literal.
- §5.2.5.C: "Slopes in excess of 20% are not preferred" for smooth-exterior pipe
  (RCP, CPP-D) specifically — this is not a flat 20% ceiling for all pipe.

## Cross-Manual Notes

- HDM Ch.2 §2.7 — Rational Method full form (variables, coefficients).
- HDM Ch.4 §4.9 — Pipe materials; §4.9.3 chemistry limits for CMP use;
  §4.9.4 pipe cover requirements (referenced throughout §5.3.4).
- HDM Ch.4 Table 4-1 — Culvert design storm frequencies (invoked by §5.3.1
  when a storm drain segment is classed as a culvert).
- HDM §5.2.6 — Culvert classification trigger (any segment crossing roadway
  embankment / travel way with overtopping risk).
- SWM Ch.8 — PGCo storm drain / Rational Method and inlet sizing parallels;
  flag differences in design frequency between HDM (10-yr on-grade, 100-yr HGL
  check) and SWM (PGCo may use different frequencies for minor streets).
- HEC-22 (FHWA, 2009, 3rd ed.) — Section 5.2.4 Spacing uses HEC-22 Chapter 4
  as the reference methodology; FHWA Hydraulic Toolbox named as approved
  software alternative.
- MDOT SHA Office of Structures *Manual for Hydrologic and Hydraulic Design*
  (2020) — bridge-deck spread limits referenced in §5.2.1.

## Word Budget

Target output `hdm/ch05a_overview_design_spread.md`: 1,800–2,400 words.
The Table 5-1 reproduction alone will consume ~250 words; keep prose tight.
