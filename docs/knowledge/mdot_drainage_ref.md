# MDOT SHA Highway Drainage Manual — Reference

**Source:** `docs/manuals/MDOTSHADrainageManual.pdf`
**Agency:** Maryland Department of Transportation, State Highway Administration (MDOT SHA)
**Published:** September 2023 | **Revised:** March 2026

---

## Chapter Overview

| Chapter | Title | Key Topics |
|---------|-------|-----------|
| 1 | Introduction | Background, designer responsibility, software, design aids |
| 2 | Hydrology | Rational Method, NRCS, Tc, climate change adjustments |
| 3 | Channels | Channel types, Manning's, specific energy, linings |
| 4 | Culverts | Hydraulic design, outlet protection, FEMA, skew |
| (5+) | Additional chapters | Read PDF for full coverage beyond TOC shown |

---

## Ch.1 — Introduction [HDM §1]

**Key Requirements:**
- Designer is responsible for sound engineering judgment; this manual is guidance, not a substitute for professional judgment [§1.3]
- Philosophy: provide adequate drainage at minimum cost consistent with safety, maintenance, and environmental goals [§1.4]
- State drainage law governs discharge to adjacent properties [§1.5]
- Software list and approved tools: [§1.10] — preferred tools: HEC-HMS, HEC-RAS, HY-8, StormCAD

**Design Aids** referenced throughout each chapter [§1.14]; also listed at chapter end.

---

## Ch.2 — Hydrology [HDM §2]

### Analysis Methods [§2.3.1]

| Method | Basin Size | Use |
|--------|-----------|-----|
| Rational Method | < ~200 ac | Simple peak flow, roadside ditches, inlets |
| NRCS Hydrograph | Any size | Detention sizing, complex basins, routed flows |

### Design Return Periods [§2.3.2]

| Facility | Design Storm | Check Storm |
|----------|-------------|-------------|
| Roadside ditches | 10-yr | — |
| Primary storm drainage | 50-yr | 100-yr |
| Culverts (permanent) | 50-yr | 100-yr |
| Culverts (temporary construction) | 10-yr | — |
| Bridges | Per AASHTO / FHWA | 500-yr scour check |

### Rational Method [§2.7]

```
Q = CiA
```
- Q = peak runoff (cfs) | C = runoff coefficient (dimensionless) | i = rainfall intensity (in/hr) | A = area (ac)
- **Runoff coefficients (C):** [§2.7.5]

| Land Use | C Range |
|----------|---------|
| Lawn / open space | 0.10–0.35 |
| Residential (1/4 ac lots) | 0.25–0.40 |
| Commercial / downtown | 0.70–0.95 |
| Paved areas / roofs | 0.75–0.95 |

- Rainfall intensity from IDF curves (NOAA Atlas 14) [§2.7.6]

### Time of Concentration [§2.5]

```
Tc = Tt(sheet) + Tt(shallow concentrated) + Tt(channel)
```

**Sheet Flow (NRCS TR-55 method) [§2.5.3]:**
```
Tt = (0.007 · (nL)^0.8) / (P2^0.5 · s^0.4)
```
- Tt (hr) | n = Manning's roughness | L = flow length (ft, max 300 ft) | P2 = 2-yr 24-hr rainfall (in) | s = slope (ft/ft)

**Shallow Concentrated Flow [§2.5.4]:**
```
V = k · S^0.5     (from chart)
Tt = L / (3600 · V)
```
- V (ft/s) | k = velocity factor (paved: 20.3; unpaved: 16.1) | S = slope (ft/ft)

**Channel Flow [§2.5.5]:**
```
Tt = L / (60 · V)     V from Manning's or measured
```

### NRCS Hydrograph Methods [§2.8]

**Rainfall-Runoff Equation [§2.8.7]:**
```
Q = (P - 0.2S)² / (P + 0.8S)     where  S = (1000/CN) - 10
```
- Q = runoff depth (in) | P = rainfall depth (in) | CN = NRCS curve number | S = max retention (in)

**Typical CN Values [§2.8.4–2.8.5]:**

| Land Use / HSG | A | B | C | D |
|----------------|---|---|---|---|
| Woods (good condition) | 30 | 55 | 70 | 77 |
| Open space / lawns (good) | 39 | 61 | 74 | 80 |
| 1/4-ac residential lots | 54 | 70 | 80 | 85 |
| Commercial (85% imperv.) | 89 | 92 | 94 | 95 |
| Paved parking / roofs | 98 | 98 | 98 | 98 |

HSG = Hydrologic Soil Group (A = most permeable, D = least)

### Climate Change Rainfall Adjustment [§2.9]

```
P_adjusted = P_historical × RF
```
- RF = projected rainfall ratio (from [§2.9.2] tables, varies by region, return period, and projection year)
- Apply for projects requiring long-term design life or in climate-sensitive areas [§2.9.3]

---

## Ch.3 — Channels [HDM §3]

### Channel Design Frequency [§3.4]
- Minor/roadside channels: 10-yr storm
- Primary open channels: 50-yr design; 100-yr check with freeboard

### Manning's Equation [§3.7.1]
```
Q = (1.486/n) · A · R^(2/3) · S^(1/2)
V = Q / A
R = A / P_w
```
- Q (cfs) | V (ft/s) | A = cross-section area (ft²) | R = hydraulic radius (ft) | P_w = wetted perimeter (ft) | S = slope (ft/ft)

**Manning's n Values [§3.8.3]:**

| Channel Type / Lining | n Range |
|-----------------------|---------|
| Grass-lined (good stand, dense) | 0.030–0.050 |
| Grass-lined (fair stand) | 0.025–0.035 |
| Riprap (d50 = 6–12 in) | 0.035–0.055 |
| Concrete (formed, smooth) | 0.012–0.015 |
| Earth (clean, straight) | 0.022–0.030 |
| Natural streams (minor, clean) | 0.025–0.040 |
| Natural streams (significant veg.) | 0.040–0.075 |

### Specific Energy [§3.7]
```
E = y + V²/(2g)     g = 32.2 ft/s²
```
- E = specific energy (ft) | y = flow depth (ft) | V = velocity (ft/s)
- Critical depth occurs where Fr = V / √(g·y) = 1.0

### Design Criteria [§3.3]
- Min. freeboard: 0.5 ft above design HGL [§3.3]
- Max. velocity (grass-lined): 3–6 ft/s depending on soil/lining type
- Clear zone requirements apply to channels in highway ROW [§3.3.2]
- Maintenance access required [§3.3.7]

### Channel Linings [§3.5]
- Vegetative: preferred; design for established conditions [§3.5.2]
- Stone/riprap: use D50 sizing from design velocity [§3.5.3]
- Rigid (concrete): only where velocity exceeds flexible lining capacity [§3.5.4]

---

## Ch.4 — Culverts [HDM §4]

### Design Frequency [§4.4]
- Permanent culverts: 50-yr design; 100-yr check
- Temporary culverts: 10-yr design

### Hydraulic Design [§4.7.1–4.7.2]
Two control conditions govern culvert headwater:

| Control Type | HW Governed By |
|-------------|---------------|
| **Inlet control** | Inlet geometry, shape, size, and type |
| **Outlet control** | Pipe friction, outlet submergence, tailwater |

Design headwater (HW) must not exceed:
- Embankment overtopping elevation
- Allowable HW/D ratio (typically 1.0–1.5)

**Manning's Full-Flow Pipe Capacity:**
```
Q = (0.463/n) · D^(8/3) · S^(1/2)     [circular pipe, full flow]
```
- D = pipe diameter (ft) | n = Manning's roughness (concrete: 0.013; CMP: 0.024)

### Design Features [§4.6]
- Min. culvert size: 18-in. diameter on SHA projects [§4.6.1]
- Multiple barrels: used when single barrel exceeds practical size [§4.6.2]
- End treatment options: beveled, projecting, mitered, headwall [§4.6.6]
- Safety considerations (clear zone, grates): [§4.6.7]

### Outfall Protection [§4.8]
- Riprap apron required at all culvert outlets
- Size based on outlet velocity and tailwater conditions
- Apron length and stone size from HEC-14 / HEC-23 guidance

### FEMA and Regulatory Considerations [§4.3.3]
- Culvert modifications in FEMA-regulated floodways require no-rise certification
- Section 404/401 permits may be required for work in Waters of the U.S. [§4.3.2]

---

## Software [HDM §1.10; §8.6]

| Task | Approved Tools |
|------|----------------|
| Hydrologic analysis | HEC-HMS, TR-55, WinTR-20 |
| Open channel hydraulics | HEC-RAS, StormCAD |
| Culvert design | HY-8, CulvertMaster |
| Bridge hydraulics | HEC-RAS |
| Bridge/culvert analysis | HEC-RAS |
