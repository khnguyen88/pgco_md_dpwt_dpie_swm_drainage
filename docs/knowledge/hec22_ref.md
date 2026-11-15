# FHWA HEC-22 Urban Drainage Design (4th Edition) — Reference

**Source:** `docs/manuals/hif24006.pdf`
**Publication No.:** FHWA-HIF-24-006 | **Date:** February 2024
**Authors:** Roger Kilgore, A. Tamim Atayee, George "Rudy" Herrmann
**Sponsoring Agency:** FHWA Office of Bridges and Structures, Washington, D.C. 20590
**Contract No.:** DTFH61-17-D-00035

---

## Chapter Overview

| Chapter | Title | Key Topics |
|---------|-------|-----------|
| 1 | Introduction | Purpose, scope, units, organization |
| 2 | Federal Policy | FHWA statutes, Clean Water Act, FEMA NFIP, NEPA |
| 3 | Hydrology | Rational Method, NRCS, peak flows for urban areas |
| 4 | Pavement Drainage | Gutter flow, spread, inlet efficiency, hydroplaning |
| 5 | Roadside & Median Drainage | Ditches, medians, embankments |
| 6 | Drainage of Bridges | Bridge deck drainage, scuppers |
| 7 | Storm Drain Design | Pipe sizing, HGL computation, energy losses |
| 8 | Detention Facilities | Detention ponds, outlet structures, modified rational method |
| 9 | Stormwater Pumping | Pump stations, wet wells, inflow calculations |
| 10 | Urban Water Quality Practices | BMPs, green infrastructure, structural/non-structural |

---

## Ch.2 — Federal Policy [HEC22 §2]

### Applicable Federal Statutes [§2.3]

| Statute | Section | Applicability |
|---------|---------|--------------|
| Clean Water Act | §402 (NPDES) / §404 (Wetlands fill) | Stormwater discharges; fill in Waters of the U.S. |
| FEMA National Flood Insurance Act | 42 U.S.C. §4001 | Floodplain development; no-rise requirement |
| NEPA | 42 U.S.C. §4321 | Environmental review for federal-aid projects |
| Endangered Species Act | 16 U.S.C. §1531 | Species/habitat in drainage footprint |
| National Historic Preservation Act | 54 U.S.C. §300101 | Historic sites within project area |
| Rivers and Harbors Act of 1899 | 33 U.S.C. §401/§403 | Obstructions in navigable waters |
| Section 4(f) / Section 6(f) | Transportation Act 1966 | Use of parks, recreational lands, refuges |

---

## Ch.3 — Hydrology [HEC22 §3]

### Rational Method (Urban Basins)
```
Q = CiA
```
- Q = peak runoff (cfs) | C = runoff coefficient | i = rainfall intensity (in/hr) for Tc duration | A = area (ac)
- **Valid for:** A < 200 ac; urban catchments with uniform characteristics
- Composite C: `C_comp = Σ(Ci × Ai) / A`

**Runoff Coefficients (C) — Typical Urban Values:**

| Surface / Land Use | C |
|--------------------|---|
| Paved streets, rooftops | 0.70–0.95 |
| Lawns (flat, sandy soil) | 0.05–0.10 |
| Lawns (average grade, clay) | 0.13–0.17 |
| Business areas (downtown) | 0.70–0.95 |
| Residential (single-family) | 0.25–0.50 |
| Industrial | 0.50–0.90 |

### Rainfall Intensity
- Obtain from regional IDF curves or NOAA Atlas 14
- Duration = Tc (time of concentration for the basin)

---

## Ch.4 — Pavement Drainage [HEC22 §4]

### Gutter Flow — Triangular Section
```
Q = (Ku / n) · Sx^1.67 · S^0.5 · T^2.67
```
- Q = gutter flow (cfs) | Ku = 0.56 (U.S.) | n = Manning's roughness (pavement: 0.016 asphalt, 0.016 concrete)
- Sx = cross slope (ft/ft) | S = longitudinal slope (ft/ft) | T = spread from curb (ft)

### Allowable Spread (T) Design Criteria
- High-speed roadways (≥ 45 mph): spread must not encroach on travel lane
- Urban arterials/collectors: spread limited to curb lane
- Local streets: spread limited to half of roadway width
- Check hydroplaning risk: hydroplaning begins at V ≈ 55 mph if T is excessive

### Curb and Gutter Sections — Manning's n
| Surface | n |
|---------|---|
| Concrete gutter | 0.013–0.016 |
| Asphalt gutter | 0.016 |
| Rough asphalt | 0.016–0.018 |

### Inlet Types and Efficiency [§4.X]

| Inlet Type | Best Application | Clogging Risk |
|------------|-----------------|--------------|
| Curb-opening | Flat longitudinal grades; sag points | Low |
| Grate inlet | High-flow interception; shoulders | High (debris) |
| Combination | High efficiency; sag points | Low |
| Slotted drain | Uniform longitudinal distribution | Moderate |

**Inlet Interception Efficiency:**
```
E = Qi / Q     (fraction of approaching gutter flow captured)
```
- Curb opening length for 100% interception: `L_T = KT · Q^0.42 · S^0.3 · (1/(nSx))^0.6`
- Bypass flow (carryover): Qb = Q × (1 - E) — route to next downstream inlet

---

## Ch.7 — Storm Drain Design [HEC22 §7]

### Design Criteria
- Design for 10-yr storm (minor system); check HGL for 100-yr
- HGL must remain below grate/inlet rim elevation under design storm
- Min. velocity: 2.5 ft/s full-flow (self-cleaning); max: 10 ft/s (erosion protection)
- Min. pipe cover: 2 ft under pavement; 1 ft other areas

### Manning's Equation — Circular Pipe (Full Flow)
```
Q = (0.463/n) · D^(8/3) · S^(1/2)
V = Q / A = (0.590/n) · D^(2/3) · S^(1/2)
```
- D = pipe diameter (ft) | n = Manning's roughness

**Manning's n — Pipe Materials:**
| Material | n |
|----------|---|
| Concrete pipe (CCP) | 0.011–0.013 |
| Corrugated metal pipe (CMP) | 0.021–0.025 |
| Smooth HDPE / PVC | 0.009–0.011 |
| Spiral rib metal pipe | 0.012–0.015 |

### Energy Losses at Structures
```
h_L = K · V²/(2g)     g = 32.2 ft/s²
```
- K = loss coefficient (access hole: 0.5; bends: 0.1–0.4; expansions: 0.5; contractions: 0.1–0.3)

### HGL Computation
- Compute from outfall back upstream (energy equation)
- Apply friction losses between structures: `hf = Sf · L` where `Sf = (Qn / 1.486AR^(2/3))²`
- Apply minor losses at each access hole/inlet

---

## Ch.8 — Detention Facilities [HEC22 §8]

### Modified Rational Method (Small Basins, A < 20 ac)
```
Vs = 0.5 · (Qi - Qo) · tc × 60
```
- Vs = required storage volume (ft³) | Qi = inflow peak (cfs) | Qo = allowable outflow (cfs) | tc = Tc (min)

### Outlet Structure Formulas

**Orifice (submerged or free):**
```
Q = Cd · A · √(2g · h)     Cd ≈ 0.6;  g = 32.2 ft/s²
```
- A = orifice area (ft²) | h = head above centroid (ft)

**Broad-Crested Weir:**
```
Q = Cw · L · H^1.5     Cw ≈ 3.3 (U.S., free flow)
```
- L = weir length (ft) | H = head above weir crest (ft)

**Sharp-Crested Weir:**
```
Q = 3.33 · L · H^1.5     [without end contractions, U.S.]
Q = 3.33 · (L - 0.2H) · H^1.5    [with end contractions]
```

### Sizing Approach
1. Establish pre-development (allowable) peak outflow Qo for each design storm
2. Route inflow hydrograph through storage with outlet structure
3. Iterate outlet size until peak outflow ≤ Qo
4. Use Level Pool Routing: `dS/dt = I - O` (storage indication method)

---

## Ch.10 — Urban Water Quality [HEC22 §10]

### BMP Categories

| Category | Examples | Mechanism |
|----------|---------|-----------|
| Structural retention | Bioretention, rain gardens | Infiltration, ET |
| Structural filtration | Sand filters, media filters | Filtration |
| Structural detention | Wet ponds, extended detention | Settling, biological |
| Non-structural | Pervious pavement, street sweeping | Source control |
| Green infrastructure | Green roofs, tree boxes, cisterns | Retention, reuse |

### Design Considerations
- Select BMPs based on: drainage area, soil infiltration rate, available space, contributing land use
- Hotspot sites (high oil/grease loading): require pretreatment before infiltration BMPs
- Maintenance access: critical for long-term BMP performance; include in design

---

## Key Cross-References with PGCo and MDOT

| Topic | HEC22 | PGCo SWM | MDOT HDM |
|-------|-------|----------|----------|
| Rational Method | §3 | §8.2.1 | §2.7 |
| Manning's (pipe) | §7 | §8.3.3 | — |
| Manning's (channel) | — | §8.4 | §3.7 |
| NRCS CN Method | §3 | §8.2.4 | §2.8 |
| Detention sizing | §8 | §9.6 | — |
| Culvert hydraulics | — | §8.5 | §4.7 |
| Water quality BMPs | §10 | §9.7 | — |
