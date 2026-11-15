# PGCo Stormwater Management Design Manual — Reference

**Source:** `docs/manuals/Stormwater Management Design Manual (PDF).pdf`
**Agency:** Prince George's County, Dept. of Permitting, Inspections & Enforcement (DPIE)
**Issue Date:** September 30, 2014

---

## Chapter Overview

| Chapter | Title | Key Topics |
|---------|-------|-----------|
| 1 | Introduction | Background, Chesapeake Bay Critical Area, NPDES MS4, TMDL |
| 2 | Report & Plan Standards | Digital drawings, plan notes, certifications, sections |
| 3 | Permit Processing | 3-phase review, fees, as-built approval, special drain permits |
| 4 | 100-Year Floodplain | FEMA floodplains, PGCo authority, fill limits, GIS delineation |
| 5 | Site Development Concept Plan (SDCP) | ESD, MDE 3-phase review, exemptions, variances |
| 6 | Site Development Plan (SDP) | SWM design, E&S control overlay plan |
| 7 | Final Plan | SDRG permit, SDFG permit, street construction permit |
| 8 | Storm Drain Design Criteria | Rational Method, Tc, closed systems, open channels, culverts |
| 9 | Structural Practices Design Criteria | Ponds, underground attenuation, filtering systems |

---

## Permit Process Summary [SWM Ch.3 & Ch.5–7]

```
Phase 1 → Site Development Concept Plan (SDCP)
           └─ MDE First Phase Review (ESD concept approval)
Phase 2 → Site Development Plan (SDP)
           └─ MDE Second Phase Review (SWM design approval)
Phase 3 → Final Plan (SDRG / SDFG Permit)
           └─ MDE Third Phase Review → Construction
```

- Phase 1 Concept Approvals: Land Development Concept Stage [SWM §3.1.2]
- Phase 2 Entitlement Approvals [SWM §3.1.3]
- Phase 3 Final Approvals and Permits [SWM §3.1.4]
- Special Drain Permits: required for work outside normal plan review [SWM §3.4]
- Permit validity, extensions, revisions: [SWM §5.6, §6.3, §7.6]

---

## ESD & SWM Sizing Volumes [SWM §5.2.4; §9.6]

| Volume | Storm Event | Purpose |
|--------|------------|---------|
| ESDv / WQv | 1-inch design storm | Water quality treatment |
| CPv | 1-yr, 24-hr storm | Channel protection |
| Qp10 | 10-yr storm | Overbank flood protection |
| Qp100 | 100-yr storm | Extreme flood protection |

**WQv Formula [SWM §5.2.4]:**
```
WQv = P × Rv × A / 12
Rv = 0.05 + 0.009(I)    (I = % impervious, 0–100)
```
- WQv in ac-ft | P = 1.0 in | A = drainage area (ac)
- Example: 5-ac site, 60% impervious → Rv = 0.05 + 0.009(60) = 0.59; WQv = 1.0 × 0.59 × 5 / 12 = 0.246 ac-ft

---

## Storm Drain Design Criteria [SWM §8]

### Hydrologic Methods
- **Rational Method:** Q = CiA — use for A < 200 ac [§8.2.1]
- **NRCS Method:** for larger areas, complex routing, or detention sizing [§8.2.4]
- **Tc:** sheet flow + shallow concentrated flow + channel flow [§8.2.2]
- **Rainfall Intensity:** per IDF curves (PGCo / NOAA Atlas 14) [§8.2.3]

### Closed System (Pipe) Criteria [§8.3]
- Min. pipe diameter: 15 in. (public systems)
- Min. slope: maintain V ≥ 2.5 ft/s (self-cleaning)
- Hydraulic gradient must stay below rim elevation under design storm
- Design storm: 10-yr for minor; check 100-yr for major
- Utilities conflict spacing requirements apply [§8.3.2]

### Open Channel Design [§8.4]
```
Q = (1.486/n) · A · R^(2/3) · S^(1/2)
```
- Design for 10-yr storm; check 100-yr
- Max velocity (grass-lined): 3–5 ft/s depending on soil/lining
- Min. freeboard: 0.5 ft above design water surface
- Drainage swales and surface drainage easements: [§8.3.8]

### Outfalls [§8.3.7]
- Energy dissipation required at all outfalls
- Riprap apron or other approved dissipator

---

## 100-Year Floodplain [SWM Ch.4]

- Jurisdictional authority: PGCo and FEMA [§4.2]
- No net rise in BFE for floodway encroachments
- GIS-based delineation required for new submittals [§4.6]
- Previously approved studies acceptable under specific conditions [§4.7]
- Private consultant studies require extensive data package [§4.9.1]
- Floodplain buffer required [§4.11] | Easements required [§4.12]
- Net tract area excludes floodplain [§4.13]

---

## Structural BMPs [SWM §9.7]

| BMP Type | Section | Notes |
|----------|---------|-------|
| Ponds (wet, dry, extended detention) | §9.7.1 | Most common structural BMP |
| Underground Attenuation Facilities | §9.7.2 | Subsurface storage chambers/pipes |
| Stormwater Filtering Systems | §9.7.3 | Sand filters, bioretention, etc. |

- Approval authorities: DPIE, PGSCD, MDE, Municipalities, M-NCPPC [§9.3]
- Maintenance agreement required for all private facilities [§9.5]
- BMP Summary Table required in all submittals [§9.6.5]
- Easements required for all structural BMPs [§9.6.6]
- H&H computations required: ESDv, WQv, CPv, Qp10, Qp100 [§9.6.1–9.6.4]
