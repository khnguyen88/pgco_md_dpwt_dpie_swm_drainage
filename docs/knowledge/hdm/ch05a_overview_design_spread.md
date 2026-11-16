# HDM Ch.5 — Overview, General Considerations, Design Frequency & Design Spread
**Source:** `docs/manuals/MDOTSHADrainageManual.pdf`
**Pages:** 5-1 to 5-10 (PDF pages 139–148)

## Overview
Opens the MDOT SHA storm drain chapter: purpose and consequences of inadequate drainage, the chapter's glossary (§5.1.4), general layout/inlet/conduit/access/utility considerations (§5.2), and the two criteria that anchor all inlet and pipe design: design frequency (§5.3.1, 10-yr pipe sizing with 25-yr and 100-yr hydraulic grade line checks) and design spread (§5.3.2, Table 5-1). No equations appear in this range; equations 5.1 onward start with inlet design (see ch05b). Classification below follows the verb actually used in the manual (README convention); where the manual's verb is weaker or stronger than a common reading, it is noted.

## 5.1 Overview

### 5.1.1 Introduction [HDM §5.1.1, p.5-1]
Chapter covers system planning, hydrology, pavement drainage, gutter flow, inlet and manhole spacing, pipe sizing and hydraulic grade line (HGL) calculations, end treatments and outfall protection, maintenance, and control of runoff from future development.

### 5.1.2 Consequences of Inadequate Drainage [HDM §5.1.2, p.5-1]
- Unsafe traffic conditions from water and ice on the roadway.
- Traffic delays and vehicle damage from ponding in sags or excessive spread.
- Damage to adjacent property from water flowing/splashing over the curb.
- Weakening of roadway base and subgrade from saturation due to frequent ponding.

### 5.1.3 General Design Guidelines [HDM §5.1.3, p.5-1 to 5-2]
- A storm drain system = inlets, manholes, pipes, and outlet structures that receive and convey runoff to a channel, water body, or piped system.
- **RECOMMENDED** — Design with consideration for future development where appropriate.
- **RECOMMENDED** — Avoid existing utilities where feasible.
- **RECOMMENDED** — Minimize outfall erosion potential; outfall stable for the design storm.
- **RECOMMENDED** — Coordinate drainage design with construction staging of large projects to maintain positive drainage throughout construction.

### 5.1.4 Definitions [HDM §5.1.4, p.5-2 to 5-3]

| Term | Definition |
|------|-----------|
| Bypass | Carryover flow that bypasses an inlet on grade and is carried in the street/channel to the next inlet downgrade. |
| Combination Inlet | Drainage inlet usually composed of a curb opening and a grate opening. |
| Crown | Inside top of the pipe (soffit). |
| Curb Opening | Opening in the curb providing drainage relief. |
| Drop Inlet | Box sized to match the storm drain pipe; provides a base for the grate frame. |
| Equivalent Cross Slope | Computed straight cross slope with conveyance capacity equal to that of the given compound cross slope. |
| Flanking Inlets | Inlets placed upstream and on either side of an inlet at the low point of a sag vertical curve; intercept debris as slope decreases and relieve the low-point inlet. |
| Frontal Flow | Portion of gutter flow occupying the width of the grate. |
| Side-Flow Interception | Flow intercepted along the side of a grate inlet (vs. frontal). |
| Grate Inlet | Inlet with a grate in the roadway section or in a roadside swale/channel. |
| Grate Perimeter | Sum of all grate side lengths, except any side adjacent to a curb or barrier wall is not counted in weir-flow computations. |
| Gutter | Portion of roadway adjacent to the curb that conveys runoff. Composite gutter: section next to curb with steeper cross slope than the adjacent pavement/shoulder/parking lane. Uniform gutter: one constant cross slope. |
| Hydraulic Grade Line | Locus of elevations to which water would rise in piezometer tubes along a pipe run (pressure head + elevation head); equals energy grade line minus velocity head. |
| Inlet Efficiency | Ratio of flow intercepted by an inlet to total gutter flow. |
| Invert | Inside bottom of the pipe. |
| Lateral Line | (Lead) Has inlets connected but no other storm drains; usually 24 in. or less in diameter; tributary to the trunk line. |
| Positive Drainage | Continuous downhill grades in which water flows without ponding. |
| Pressure Head | Height of a water column exerting unit pressure equal to the water pressure. |
| Sag Point / Major Sag Point | Low point in a vertical curve. A **major** sag point is a low point that can overflow only if water ponds to a depth of **2 ft or more**. |
| Slotted Drain / Trench Drain Inlets | Slotted drain: continuous slot in the top of a pipe that intercepts, collects, transports flow. Trench drains: removable narrow grates on a tray or preformed trench. |
| Storm Drain | Closed or open conduit conveying collected stormwater to an adequate outfall; laterals/leads, trunk lines/mains. Culverts connected to the system are part of it. |
| Splash-Over | Portion of frontal flow that skips over the grate and is not intercepted. |
| Spread | Width of stormwater flow measured laterally from the roadway curb. |
| Sump Inlet | Any inlet placed at a sag point. |
| Trunk Line | Main storm drain line ("main"); laterals connect at inlet structures, access holes, or pipe tees. |
| Velocity Head | Quantity proportional to kinetic energy of flowing water, expressed as head: `V²/2g` |

## 5.2 General Considerations [HDM §5.2, p.5-3]
Placement and hydraulic design should consider damage to adjacent property, risk of traffic interruption from flooding, design speed and traffic service requirements, utility impacts, access, and funding.

### 5.2.1 Bridge Decks [HDM §5.2.1, p.5-3]
- Many short bridges may not need drainage; longer/wider decks may need facilities.
- **PROHIBITED (avoid)** — Bridge designs with sags, flat, or zero gradients should be avoided; otherwise an extensive drainage system is required.
- **REQUIRED** — Coordinate any drainage system interacting with a bridge deck with MDOT SHA Office of Structures.
- **RECOMMENDED** — Intercept water flowing downgrade in closed approach sections so it does not run onto the bridge.
- **PROHIBITED** — Longitudinal runs of piping should not be used on bridges; no drainage system shall be placed in or attached to any substructure unit unless approved by the Office of Structures.
- **REQUIRED** — Spread limited to that in the Office of Structures *Manual for Hydrologic and Hydraulic Design* (MDOT SHA OOS, 2020) [HDM §5.2.1, p.5-3].

### 5.2.2 Hydrology [HDM §5.2.2, p.5-4]
- **REQUIRED** — Design storm drain systems using the Rational Method (`Q = CiA`; full form HDM §2.7) (imperative in manual; restated "shall" at §5.3, p.5-9).
- **REQUIRED** — Model time of concentration to each inlet accurately, using a **minimum of 5 minutes** (imperative wording).
- **REQUIRED** — Systems with detention storage, pumping stations, or large/complex storm systems require a runoff hydrograph.
- Rational Method and hydrograph methods are in HDM Ch.2.

### 5.2.3 Storm Drain System Layout [HDM §5.2.3, p.5-4 to 5-5]
- **RECOMMENDED** — Pipes should not decrease in size progressing downstream regardless of available gradient. (Manual verb is "should not"; the spec treats this as PROHIBITED — treat as a firm design rule.) **ALLOWABLE (with approval)** — connection to an existing smaller pipe at project extents with Highway Hydraulics Division (HHD) approval [p.5-4].
- **RECOMMENDED** — Use MDOT SHA precast round base structure details as much as possible (constructability, cost, flexibility for non-90-degree connections). Refer to MDOT SHA Book of Standards for structure pay depths.
- **REQUIRED** — Designers "must ensure" adequate room in the structure for all pipe connections, with a **minimum 6 in. concrete wall "leg" between openings** (accounts for 2 in. opening clearance from pipe outer diameter) [p.5-4].
- **RECOMMENDED** — Minimize vertical depth payment for structures in excess of minimum pay depth, except where other constraints govern.
- **RECOMMENDED** — Locate storm drain to avoid conflicts with foundations, utilities (subsurface/above-ground), and obstacles; coordinate with utility owners in design phase (described as of high importance). Consider construction phasing and maintenance of flows (storm drains may need to be complete/partially built); avoid damage from traffic barrier placement.
- Trunk line on one side of roadway is the primary MDOT SHA practice. **ALLOWABLE** — Dual trunk lines on each side when lateral crossings are difficult/costly. **PROHIBITED (discouraged)** — Central trunk lines, but "may be used" if determined the most appropriate alignment.
- Reconstruction projects: evaluate partial or whole reuse of existing system (condition/remaining life, capacity, replacement/maintenance/access costs, utility clearances).

### 5.2.4 Inlets [HDM §5.2.4, p.5-4 to 5-5]
"Inlets" includes grate, curb, combination, slotted, etc. Inlets are sized and located to limit spread on traffic lanes to tolerable widths for the design storm per §5.3.2.
- **REQUIRED** — On closed-section roadways (curbing or barrier), use curb opening inlets unless inappropriate; alternative inlet types must be approved by HHD [p.5-4 to 5-5].
- **REQUIRED** — Provide inlet depression / gutter pan depression at all curb opening inlets unless specifically directed otherwise in the contract documents [p.5-5].
- **RECOMMENDED** — Locate grate inlets outside through traffic lanes.
- **PROHIBITED** — Grate inlets should not be used on bicycle-forward facilities (cycle tracks, bike lanes). **REQUIRED** — All grate inlets shall be bicycle safe where used on roads allowing bicycle travel [p.5-5].
- **RECOMMENDED** — Curb inlets "greatly preferred" over grate inlets at major sag locations (debris handling). **REQUIRED (sizing rule)** — When grate inlets must be used at sags, assume they are half (50%) plugged with debris and size accordingly [p.5-5].
- **RECOMMENDED** — Where ponding on travel lanes may occur from sump inlet clogging, place at least one flanking inlet away from the sump at approx. **0.2 vertical ft above the sag low point** [p.5-5]. (Spec lists as REQUIRED; manual verb is "place" — treat as expected practice.)
- **RECOMMENDED** — Locate inlets upgrade of all public road connections, commercial entrances, and bridges (avoid icing); integrate into system design, not as add-ons.
- **RECOMMENDED** — Provide inlets in superelevation transitions approx. **50 to 100 ft upgrade** of the 0% cross slope (level) section to prevent flow across the roadway at the transition. See §5.3.3 [p.5-5].

### 5.2.5 Storm Drain Conduit [HDM §5.2.5, p.5-5 to 5-7]

**A. Pipe Materials** — See HDM §4.9 Pipe Materials [p.5-5].

**B. Minimum Longitudinal Slope** [p.5-5]
- **REQUIRED** — Full-flow velocities not less than **2.5 fps**. (Reiterated desirable minimum 3 fps in §5.3.4.B, p.5-21 — **RECOMMENDED**.)
- **RECOMMENDED** — On very flat grades, design so velocities increase progressively along the pipe system; check all drains for sufficient velocity to deter sedimentation.
- **REQUIRED** — Pipe velocities must be provided in storm drain computations.
- **0.5%** is the minimum slope for constructability. **ALLOWABLE (with approval)** — Slopes flatter than 0.5% must be approved by the Highway Hydraulics Division.

**C. Maximum Longitudinal Slope** [p.5-5]
- **PROHIBITED (avoid)** — Uniform-flow velocities in excess of **10 fps** (abrasion).
- **RECOMMENDED (not preferred)** — Slopes in excess of **20%** with smooth-exterior pipe (RCP, CPP type D) because of anchor block need. This is specific to smooth-exterior pipe, not a flat ceiling for all pipe. If anchor blocks are used, install at **every other pipe joint, as a minimum**.
- **RECOMMENDED** — Corrugated pipe (CPP Type S, CPDP, PPWP, CMP) preferred on steep slopes.
- **PROHIBITED (should not)** — CMP where abrasive bed load is expected or where pH/resistivity are beyond the ranges in HDM §4.9.3.
- Steep terrain: large elevation differences may be accommodated with drop structures ("step down" manholes) to reduce pipe gradient.

**Step-down manhole protection** [p.5-6]
- **RECOMMENDED** — Provide needed protection against deterioration of the manhole bottom; provide drip stone landings per MDOT SHA standards. Typically when the vertical difference between inlet-pipe invert and outlet-pipe invert is **6 ft or greater** AND any one of:
  - flow expected to carry abrasive material;
  - continuous live flow, or live flow lasting several days, expected;
  - main pipe size **48 in. or greater** in diameter (circular), or hydraulic opening **12 sf or greater** (non-circular).

**D. Invert Drop Across Structures** [p.5-6]
- Purpose: construction robustness, prevent ponding/sedimentation in structures, offset structure energy losses.
- **REQUIRED (standard design)** — Standard drop from pipe invert in to pipe invert out of a structure = **0.2 ft** for equal-sized pipes.
- **RECOMMENDED** — Where pipe size increases across a structure (out larger than in), set inside crowns at the same elevation; invert drop then equals the difference in pipe size.

**E. Alignment Changes** [p.5-6]
- Most horizontal/vertical alignment changes use standard structures (manholes, inlets with access).
- **ALLOWABLE (with approval)** — Buried junction boxes where access is not practicable, with HHD approval.
- **REQUIRED** — Minimum half-benching for any structure with two or more pipe connections (see §5.7).
- **ALLOWABLE** — Pipe-on-radius solution where standard structures are infeasible or there is significant bend loss. Pipe laid on a radius is to be **concrete only**; may use beveled pipe (one side shorter). Bevel pipe is costly and hard to install; prefabricated elbows are generally more economical, with a design exception, where three or more joints of bevel pipe would be required.
- Minimum obtainable radius depends on manufacturer: (1) spigot/tongue length, (2) pipe joint length.
- **ALLOWABLE (design exception)** — Radius pipe only where it is impossible or extremely impractical to place structures; requires design exception with approval of the **Highway Hydraulics Division Chief**.
- **PROHIBITED** — Field connection elbows are not allowed.

**F. Extension of Existing Pipes** [p.5-7]
- **REQUIRED** — Designers specify the connection type in the contract documents. Methods that can be used (**ALLOWABLE**):
  - Remove a portion of existing pipe for a clean joint surface; extension same type as existing with compatible joint (recommended where alignment does not change).
  - Construct a manhole or junction box connecting existing pipe to extension.
  - Design a collar enveloping ends of existing pipe and extension.
  - Consider replacing the entire length depending on existing pipe condition.

### 5.2.6 Culverts [HDM §5.2.6, p.5-7]
- **REQUIRED** — Any part of a storm drain system that crosses a roadway embankment or travel way and poses an overtopping risk shall be designed as a culvert (triggers Table 4-1 design storm, see §5.3.1).

### 5.2.7 Roadside Channels and Ditches [HDM §5.2.7, p.5-7]
- **RECOMMENDED** — Intercept large runoff before it reaches the highway (reduce sediment/debris on roadway and gutter flow). Surface channels should have adequate capacity for design runoff and be located/shaped to avoid a traffic hazard.
- Where design velocities permit, channels should have a vegetative lining; other linings where vegetation will not control erosion (see HDM Ch.3). Right-of-way restrictions/costs in urban areas often make roadside ditches impracticable.

### 5.2.8 Median Drainage [HDM §5.2.8, p.5-7]
- **REQUIRED** — Median runoff must be factored into roadway drainage design.
- Wide open-section medians typically sloped to receive and convey runoff from adjacent lanes/shoulders to median inlets. Narrow raised medians typically slope toward the roadway: flow runs along the median edge ("catch curb and gutter", gutter sloping toward the curb) or across the roadway as sheet flow ("spill curb and gutter", gutter sloping away from the curb).
- **RECOMMENDED** — Raised medians **wider than 6 ft** should generally incorporate catch curb and gutter (retain long-duration runoff such as snow melt; prevent flow across travel lanes), with inlets at the low point / low end of the median.
- **PROHIBITED (should not assume)** — Do not assume gutter pans capture the entire median runoff during the design frequency storm (limited capacity).

### 5.2.9 Flood Hazard [HDM §5.2.9, p.5-8]
- **REQUIRED** — Designer must evaluate flood hazard to adjacent properties upstream and downstream. Downstream impacts are typically assessed to meet SWM regulations for MDOT SHA projects.
- **RECOMMENDED** — Consider downstream flood elevations where tailwater may affect hydraulics; verify no adverse upstream impacts. Profile changes or open-to-closed section changes often require design to ensure positive drainage from higher to lower property; coordination with adjacent owners encouraged.

### 5.2.10 Hydroplaning [HDM §5.2.10, p.5-8]
- Hydroplaning can develop at relatively low speeds and low rainfall intensities. Controlling factors: vehicular speed; tire conditions; rainfall intensity; pavement micro/macrotexture; roadway geometrics (pavement width, cross slope, grade); pavement conditions (rutting, depressions, roughness); effectiveness of storm drain system. Designers do not control the first three.
- **RECOMMENDED** — Strive to minimize hydroplaning potential, especially for lower-intensity storms; see *Proposed Design Guidelines for Reducing Hydroplaning on New and Rehabilitated Pavements* (NCHRP 243, 1999).
- **RECOMMENDED** — Consider advance warning signs where suitable measures cannot be implemented in a high-potential or existing problem area.

### 5.2.11 Access [HDM §5.2.11, p.5-8 to 5-9]
- **REQUIRED** — Access must be provided at regular intervals for inspection and cleanout. Typically through engineered **access holes (manholes)** — the terms are synonymous and used interchangeably. Certain inlet types may provide access in lieu of manholes.
- **RECOMMENDED (avoid)** — Avoid access holes in traffic lanes; if unavoidable, keep out of the normal vehicular wheel path [p.5-9].
- Access hole design criteria: §5.3.6.

### 5.2.12 Utilities [HDM §5.2.12, p.5-9]
- **RECOMMENDED** — Avoid utilities when practical (relocation is costly, causes delays). Coordinate all utility impacts with the District Utility Engineer and utility owners. See MDOT SHA Utility Manual (MDOT SHA OOC, 2021).

### 5.2.13 Noise Barriers [HDM §5.2.13, p.5-9]
- Refer to FHWA *Noise Barrier Design Handbook* (FHWA, 2000). **PROHIBITED (discouraged)** — Strategies using a stone trench or gabions below the wall (clogging risk over time).

## 5.3 Design Criteria [HDM §5.3, p.5-9]
- **REQUIRED** — Storm drain systems shall be analyzed using the Rational Method to generate inflow.

### 5.3.1 Design Frequency [HDM §5.3.1, p.5-9]
- **REQUIRED** — Closed systems shall be sized initially so full-flow capacity is slightly greater than the computed **10-year** flow. (Sizing anchor; 25-yr and 100-yr are HGL checks, not sizing storms.)
- **REQUIRED** — HGL for the **25-year** storm must remain below finished grade.
- **REQUIRED** — HGL for the **100-year** storm must remain below top of curb.
- **REQUIRED** — If the system conveys a sag inlet requiring a **50-year** design storm for spread (Table 5-1), the **50-year** HGL must remain below finished grade for the portions of the system within the sag.
- **REQUIRED** — Where a segment is a culvert per §5.2.6, the system must convey the appropriate Table 4-1 design storm discharge from the culvert segment through the entire downstream storm drain system.
- **REQUIRED** — Where a dam or SWM pond discharges to the system, the system must convey the dam/pond design storm discharge through the entire downstream system.
- **Designer determination** — Where the project connects to downstream facilities lacking capacity for the MDOT SHA storm drain design discharges, the designer must determine the practicability of connecting. Factors: impacts to the downstream system, possibility of reducing capacity of the MDOT SHA storm drain to match downstream, resiliency, erosion potential of overland flood flows.

### 5.3.2 Design Spread [HDM §5.3.2, p.5-10]
- Design storm frequency and spread restrictions are in Table 5-1. For storms of greater magnitude, spread can be allowed to use "most" of the pavement as an open channel.
- **RECOMMENDED** — For single-lane roadways and ramps, at least **8 ft** of travel lane should remain unflooded for design conditions (manual verb "should"; spec lists REQUIRED).
- **REQUIRED (classification)** — Shoulder areas used as part-time travel lanes shall be considered travel lanes (manual: "should be considered"; treat as travel lanes for spread).

**Table 5-1: Criteria for Inlet Design** [HDM Table 5-1, p.5-10]

| Condition | Design Speed | Design Storm | Additional Design Spread Restrictions |
|-----------|-------------|--------------|----------------------------------------|
| **Interstate** | | | |
| On-Grade | All | 10-year | Shoulder Width |
| Sag Point | All | 50-year | Shoulder Width |
| **Principal Arterial** | | | |
| On-Grade | ≤ 45 mph | 10-year | Maximum Encroachment to ½ Travel Lane |
| On-Grade | > 45 mph | 10-year | Maximum Encroachment 3 feet into Travel Lane |
| Sag Point | All | 50-year | Maximum Encroachment 3 feet into Travel Lane |
| **Minor Arterial, Collector** | | | |
| On-Grade | ≤ 45 mph | 10-year | Maximum Encroachment to ½ Travel Lane |
| On-Grade | > 45 mph | 10-year | Maximum Encroachment 3 feet into Travel Lane |
| Sag Point | All | 25-year | Maximum Encroachment to ½ Travel Lane |
| **Local** | | | |
| On-Grade | All | 5-year | Maximum Encroachment to ½ Travel Lane |
| Sag Point | All | 10-year | Maximum Encroachment to ½ Travel Lane |

Notes (verbatim):
1. Maximum design spread of 8 feet on all roadways.
2. Rainfall intensity and peak discharge are to be determined based on the design storm and methodologies outlined in Section 2.7. The minimum design rainfall intensity is 3 in/hr.
3. There shall be no encroachment into the travel lane on interstates.
4. Spread width includes the width of bike lanes. The designer may justify a smaller spread when the roadway cross section includes a bike lane and should consider the volume of bicyclists and the depth of flow within the bike lane.

## Allowable / Required / Prohibited Summary

**REQUIRED**
- Rational Method for storm drain inflow; Tc minimum 5 min; hydrograph for detention/pumping/complex systems [§5.2.2, p.5-4; §5.3, p.5-9].
- Min 6 in. concrete leg between openings in structure wall [§5.2.3, p.5-4].
- Curb opening inlets on closed-section roadways (alternatives need HHD approval) [§5.2.4, p.5-4].
- Inlet/gutter pan depression at all curb opening inlets unless directed otherwise [§5.2.4, p.5-5].
- Grate inlets bicycle safe where bicycle travel is allowed; 50% clogging assumption for grates at sags [§5.2.4, p.5-5].
- Full-flow velocity not less than 2.5 fps; min slope 0.5% [§5.2.5.B, p.5-5].
- Standard invert drop 0.2 ft across equal-size pipes [§5.2.5.D, p.5-6].
- Half-benching for structures with 2+ pipe connections [§5.2.5.E, p.5-6].
- Segments crossing embankment/travel way with overtopping risk designed as culverts [§5.2.6, p.5-7].
- Size for 10-yr full-flow; 25-yr HGL below finished grade; 100-yr HGL below top of curb; 50-yr HGL below grade in sags with 50-yr spread; downstream conveyance of culvert (Table 4-1) and dam/pond discharges [§5.3.1, p.5-9].
- Spread per Table 5-1; max 8 ft spread; min design intensity 3 in/hr; no encroachment into interstate travel lanes [Table 5-1, p.5-10].
- Office of Structures approval for any drainage attached to bridge substructure [§5.2.1, p.5-3].

**ALLOWABLE**
- Connection to smaller existing pipe at project extents with HHD approval [§5.2.3, p.5-4].
- Dual trunk lines (each side of roadway) [§5.2.3, p.5-4]; central trunk line if most appropriate (discouraged).
- Slopes flatter than 0.5% with HHD approval [§5.2.5.B, p.5-5].
- Buried junction boxes with HHD approval [§5.2.5.E, p.5-6].
- Radius concrete pipe only, by design exception with HHD Chief approval, only where structures are impossible/extremely impractical [§5.2.5.E, p.5-6].
- Existing pipe extension methods (clean joint, manhole/junction box, collar, full replacement) [§5.2.5.F, p.5-7].
- Spread using "most" of pavement for storms greater than design [§5.3.2, p.5-10]; designer may justify smaller spread with bike lane (Note 4).

**RECOMMENDED**
- Desirable min full-flow velocity 3 fps [§5.3.4.B, p.5-21; cross-ref].
- Pipes should not decrease in size downstream [§5.2.3, p.5-4].
- Flanking inlet(s) approx. 0.2 ft above sag low point where ponding on travel lanes could result from clogging [§5.2.4, p.5-5].
- Curb inlets over grate inlets at major sags; grate inlets outside through lanes [§5.2.4, p.5-5].
- Inlets upgrade of public road connections, commercial entrances, bridges; inlets 50–100 ft upgrade of 0% cross slope in superelevation transitions [§5.2.4, p.5-5].
- Corrugated pipe on steep slopes; anchor blocks every other joint minimum if used [§5.2.5.C, p.5-5].
- Drip stone landings in step-down manholes when invert drop >= 6 ft plus abrasive flow, continuous live flow, or main >= 48 in. / >= 12 sf [§5.2.5.C, p.5-6].
- Match inside crowns where pipe size increases [§5.2.5.D, p.5-6].
- Catch curb and gutter on raised medians wider than 6 ft [§5.2.8, p.5-7].
- At least 8 ft of single-lane roadway/ramp travel lane unflooded [§5.3.2, p.5-10].
- Keep access holes out of traffic lanes / wheel paths [§5.2.11, p.5-9].

**PROHIBITED / AVOID**
- Velocities > 10 fps uniform flow (avoid) [§5.2.5.C, p.5-5].
- Slopes > 20% with smooth-exterior pipe (RCP, CPP-D) not preferred [§5.2.5.C, p.5-5].
- CMP with abrasive bed load or pH/resistivity beyond HDM §4.9.3 ranges [§5.2.5.C, p.5-5].
- Field connection elbows [§5.2.5.E, p.5-6].
- Grate inlets on bicycle-forward facilities (cycle tracks, bike lanes) [§5.2.4, p.5-5].
- Longitudinal piping on bridges; drainage in/attached to substructure units without Office of Structures approval [§5.2.1, p.5-3].
- Reliance on gutter pans to capture all median runoff [§5.2.8, p.5-7].
- Stone trench/gabion drainage strategies below noise barriers (discouraged) [§5.2.13, p.5-9].
- Central trunk lines (discouraged) [§5.2.3, p.5-4].

## Cross-Manual Notes
- **HDM §2.7 (Ch.2)** — Rational Method full form (`Q = CiA`); Table 5-1 Note 2 defers to §2.7 for intensity/peak discharge.
- **HDM §4.9 / §4.9.3 (Ch.4)** — Pipe materials; pH/resistivity limits for CMP; §4.9.4 cover requirements (used in §5.3.4).
- **HDM Table 4-1 (Ch.4)** — Culvert design storm frequencies, invoked by §5.3.1 when a segment is a culvert (§5.2.6).
- **HDM Ch.3** — Channel linings for roadside ditches (§5.2.7).
- **SWM Ch.8 (PGCo)** — Compare storm drain design frequencies: HDM uses 10-yr on-grade (5-yr Local), 100-yr HGL check; PGCo DPIE criteria for county-maintained streets may differ — verify against SWM when a project falls under county jurisdiction.
- **HEC-22 Ch.4 (inlets/spacing) and Ch.7 (storm drain pipes/HGL)** — Underlying methodology for inlet spread and HGL work in later sections of this chapter.
- **MDOT SHA OOS *Manual for Hydrologic and Hydraulic Design* (2020)** — bridge deck spread limits (§5.2.1).
- **MDOT SHA Utility Manual (OOC, 2021)**, **FHWA Noise Barrier Design Handbook (2000)**, **NCHRP 243 (1999)** — referenced external guidance (§5.2.12, §5.2.13, §5.2.10).
- Regulatory flags: downstream impacts assessed against SWM regulations (§5.2.9); no NPDES, Chesapeake Bay Critical Area, MDE Three-Phase Review, or FEMA triggers appear in this page range.

## Key Points / Notes
- Sag-point storms are larger than on-grade: Interstate and Principal Arterial sags use 50-yr; Minor Arterial/Collector sags 25-yr; Local sags 10-yr (vs. 10-yr on-grade, 5-yr Local on-grade).
- Interstate design spread is "Shoulder Width" (literal; not a fraction of a travel lane).
- Principal and Minor Arterial/Collector on-grade criteria split at 45 mph: <= 45 mph allows 1/2 travel lane; > 45 mph allows 3 ft into the travel lane. Principal Arterial sag allows 3 ft; Minor Arterial/Collector sag allows 1/2 travel lane.
- Note 1 (8 ft max spread) caps all rows, including the "3 feet into travel lane" and "1/2 travel lane" cases.
- Several items that a checklist might treat as hard "shall/prohibited" rules are worded "should" in the manual (pipe size not decreasing, flanking inlet, 8 ft unflooded lane on single-lane roads, 3 fps/10 fps velocities); they are classified here by the manual's actual verb.
- "Access hole" and "manhole" are used interchangeably (§5.2.11).
