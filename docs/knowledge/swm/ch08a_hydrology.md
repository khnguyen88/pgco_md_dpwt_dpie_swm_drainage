# SWM Ch.8 — Hydrologic Computations (§8.1–8.2)
**Source:** `docs/manuals/Stormwater Management Design Manual (PDF).pdf`
**Pages:** PDF 144–154 (manual p.8-1 through p.8-11; §8.3 begins at the bottom of p.8-11 and is not covered here)

## Overview
Chapter 8 sets the acceptable methods, criteria and guidelines for storm drain systems, which are either closed conduit (inlets, manholes, pipes) or open (ditches, streams, culverts, improved open channels) [SWM §8.1.1, p.8-1]. §8.1 gives purpose, authority and definitions. §8.2 gives the hydrologic computations used to size conveyance systems: design storm frequency, the Rational Method (runoff coefficients, frequency correction factor), time of concentration (Tc), rainfall intensity, and the NRCS (TR-55/TR-20) method for larger areas. Much of the Tc material is adapted from the MSHA Highway Drainage Manual [SWM §8.2.2.2, p.8-6].

---

## 8.1 Storm Drain Design Plan Criteria

### 8.1.1 Introduction [SWM §8.1.1, p.8-1]
- Stormwater runoff is to be collected and conveyed either in closed conduit systems (inlets, manholes, pipes) or open systems (ditches, streams, culverts, improved open channels) [SWM §8.1.1, p.8-1].
- The chapter guides the required design and plan information provided to the County for approval and for construction of the facilities [SWM §8.1.1, p.8-1].
- ALLOWABLE (waiver): because proposed connections to existing systems may not allow all design criteria to be met, the design consultant may request a waiver with appropriate justification (bold in source) [SWM §8.1.1, p.8-1].
- Parts of the chapter were developed using the design manuals of Howard County and Montgomery County, Maryland [SWM §8.1.1, p.8-1].

### 8.1.2 Ordinance and Authority [SWM §8.1.2, p.8-1]
- Annotated Code of Maryland Article 24A 5(G) grants Prince George's County express powers to provide for drainage of low lands [SWM §8.1.2, p.8-1].
- Further defined in the PG County Code: Subtitle 23 (Roads and Sidewalks), Subtitle 24 (Zoning), Subtitle 27 (Subdivisions), Subtitle 32 (Water Quality Resources and Grading Code) [SWM §8.1.2, p.8-1].

### 8.1.3 Definitions [SWM §8.1.3, p.8-1 to 8-2]

| Term | Definition (as printed) |
|------|-------------------------|
| Closed Conduit Systems | An underground drainage system generally consisting of pipes, inlets, and/or manholes. [SWM §8.1.3, p.8-1] |
| Culvert | A pipe or closed conduit permitting drainage to cross under an embankment or road. Generally, culverts will be of one continuous size, without intermediate structures that significantly affect the hydraulic grade line. It may also be round, elliptical, square, rectangular, or another shape. [SWM §8.1.3, p.8-1] |
| Hydrology | The estimation of the volume and rate of storm water runoff from precipitation data and other watershed parameters of statistical data. [SWM §8.1.3, p.8-1] |
| Hydraulics | The calculation of flow depths and velocities for pipe and open channel systems. [SWM §8.1.3, p.8-1] |
| Open Channel Systems | A drainage system consisting of swales, ditches, and channels. [SWM §8.1.3, p.8-2] |
| Overland Flow | Unconcentrated sheet flow over either vegetated or paved surfaces. [SWM §8.1.3, p.8-2] |
| 100-Yr. Overland Flow Path | A path that overland flow follows to allow safe passage of 100-year storm flow with at least 1 foot between the overflow elevation and any entry elevation and typically indicated with flow arrows. [SWM §8.1.3, p.8-2] |
| Time of Concentration | The time for runoff to travel from the most distant point hydraulically of a relatively homogeneous watershed to a point of interest. [SWM §8.1.3, p.8-2] |

---

## 8.2 Hydrologic Computations for Design Conveyance Systems

### Design Storm Frequency [SWM §8.2, p.8-2]
- REQUIRED: the storm drain system is designed to safely convey the ultimate development 10-year storm discharge for the entire drainage area [SWM §8.2, p.8-2].
- REQUIRED exception: sites with Christiana soil complexes, Marlboro Clay formations, and Howell soils (severe limitations for foundation development per the PG County Soil Survey), or other unsuitable/associated soil types, require the system to be designed for the 100-year storm [SWM §8.2, p.8-2].
- DEFAULT: unless otherwise specified in the chapter or identified on the SDCP approval letter, the 10-year storm is the basis for all storm drain conveyance systems; see §8.5 for road culvert/bridge criteria [SWM §8.2.1, p.8-2].

### 8.2.1 Rational Method [SWM §8.2.1, p.8-2]

**Applicability by drainage area (DA)** [SWM §8.2.1, p.8-2]

| Drainage area | Method | Status |
|---------------|--------|--------|
| Storm drain systems generally | Rational Method | Used generally |
| Culvert crossings, DA < 20 ac | Rational Method | ALLOWABLE |
| 20 ac to 50 ac | Rational Method, TR-55, or TR-20 | ALLOWABLE |
| > 50 ac | TR-55 or TR-20 | REQUIRED |

```
Q = CIA                                   [SWM §8.2.1, p.8-2]
```
- Q = quantity of storm water runoff (cfs)
- C = runoff coefficient (dimensionless)
- I = rainfall intensity (inches per hour)
- A = tributary area (acres)

#### A. Runoff Coefficient [SWM §8.2.1, p.8-2 to 8-3]
- REQUIRED: C is a composite of the ultimate development "C" factors for all areas tributary to the point of study; for development it is a weighted average based on the proportion of surface area covered by impervious materials, lawns, or woods [SWM §8.2.1, p.8-2 to 8-3].
- REQUIRED (minimums): composite "C" factors in Table 8-1 are the minimum for general use, unless computations are submitted showing a lower value [SWM §8.2.1 item A.1, p.8-3].
- ALLOWABLE (encouraged): for projects with varied mixed land uses, the applicant is encouraged to calculate the composite "C" for each subarea [SWM §8.2.1 item A.1, p.8-3].

**Table 8-1 Rational Method Runoff Coefficient** [SWM Table 8-1, p.8-3]

| Zone/Development | 7% or Less | Steeper Than 7% |
|------------------|-----------|-----------------|
| C Commercial (85% Imp.) | 0.80 | 0.90 |
| I Industrial | 0.60-0.85 | 0.70-01.85 [sic] (see Notes) |
| R-P-H Garden Type Apartments | 0.60-0.85 | 0.70-0.85 |
| R-H School, Churches | 0.60-0.85 | 0.70-0.85 |
| R-T Residential (65% Imp) | 0.65 | 0.75 |
| R-10 Apartments | 0.60-0.85 | 0.70-0.85 |
| R-20 Residential | 0.60 | 0.70 |
| R-30 Residential | 0.60 | 0.70 |
| R-35 Residential | 0.60 | 0.70 |
| R-55 Residential | 0.55 | 0.65 |
| R-80 Residential | 0.50 | 0.60 |
| 1/3 Acre | 0.45 | 0.55 |
| R-R Rural Residential (25% Imp) | 0.40 | 0.50 |
| R-A Rural Agricultural | 0.30 | 0.40 |
| R-E Residential Estate | 0.30 | 0.40 |
| O-S Open Space | 0.25 | 0.35 |

**Component "C" values** — REQUIRED when composite "C" factors other than Table 8-1 are used [SWM §8.2.1 item A.2, p.8-3 to 8-4]

| Surface | C |
|---------|---|
| Impervious areas | 0.90 |
| Lawns and grass areas, slopes 7% or flatter | 0.25 |
| Lawns and grass areas, slopes greater than 7% | 0.35 |
| Wooded areas | 0.20 |

[SWM §8.2.1 item A.2, p.8-4]

#### 8.2.1.2 Rational Method Correction Factor [SWM §8.2.1.2, p.8-5]
- A frequency-of-event correction factor, CF, modifies the Rational Method runoff coefficient. Its intent is to compensate for the reduced effect of infiltration and other hydrologic abstractions during less frequent, higher intensity storms [SWM §8.2.1.2, p.8-5].
- CF is multiplied by the runoff coefficient C to produce an adjusted runoff coefficient [SWM §8.2.1.2, p.8-5].

```
C_adjusted = CF × C                       [SWM §8.2.1.2, p.8-5]
```
- CF = frequency-of-event correction factor (Table 8-2), dimensionless
- C = runoff coefficient (Table 8-1 or component values), dimensionless

**Table 8-2 Runoff Correction Factor** [SWM Table 8-2, p.8-5] *(Table from FHWA HEC-22)*

| Design Storm | Correction Factor |
|--------------|-------------------|
| ≤ 25-Year | 1.00 |
| 25-Year | 1.10 |
| 50-Year | 1.20 |
| 100-Year | 1.25 |

### 8.2.2 Time of Concentration (Tc) [SWM §8.2.2, p.8-5]
Tc is the period of time required for water to flow from the most hydrologic point within the tributary area to the point under consideration [SWM §8.2.2, p.8-5].

#### 8.2.2.1 Tc — Small Individual Drainage Areas [SWM §8.2.2.1, p.8-5]
- ALLOWABLE: for drainage areas less than 2.0 acres, the following Tc values may be used in lieu of individual calculations for each inlet or road culvert [SWM §8.2.2.1, p.8-5].
- For non-residential areas, the overall project's percent impervious within the disturbed area is used to establish the Tc [SWM §8.2.2.1, p.8-5].

| Land use | Tc |
|----------|----|
| Residential lots greater than 3,000 square feet | 10 minutes |
| Residential lots less than 3,000 square feet | 5 minutes |
| Commercial, Industrial, Apartments, or similar | 5 minutes |

[SWM §8.2.2.1, p.8-5]

#### 8.2.2.2 Tc — Large Drainage Areas [SWM §8.2.2.2, p.8-5 to 8-9]
- For storm drain systems intercepting more than 2 acres at any one inlet or headwall, Tc is calculated as defined in this section [SWM §8.2.2.2, p.8-5] (see Notes: printed as "may be calculated").
- Information is substantially adapted from the MSHA Highway Drainage Manual [SWM §8.2.2.2, p.8-6].
- Simplification: determine Tc for the 10-year frequency storm and use that time for all frequencies [SWM §8.2.2.2, p.8-6] (printed as "should be simplified").
- Homogeneous areas: Tc is the total time for runoff to flow from the most hydraulically remote point in the drainage area to the point of investigation (POI) [SWM §8.2.2.2, p.8-6].
- Heterogeneous areas with a higher "CA" product (C × A) in the most distant portions: the same method applies [SWM §8.2.2.2, p.8-6].
- Heterogeneous areas where the most distant portions have a lower "CA" product than portions nearest the POI: the method may not be valid because maximum flow may occur before runoff from the most distant portions reaches the POI. Both Tc and the drainage area should then be reduced to reflect this. The flow path should be carefully selected to be representative [SWM §8.2.2.2, p.8-6].
- Panhandle-shaped drainage areas may yield extremely long Tcs not typical for the area; likewise when a small wooded or grass area is used where the sub-area is 90% impervious. More than one path must be investigated when homogeneous areas are not present [SWM §8.2.2.2, p.8-6].

```
Tc = To + Ts + Td + Tg + Tch + Tp         [SWM §8.2.2.2, p.8-6]
```
- Tc = time of concentration (minutes)
- To = overland flow time
- Ts = swale flow time
- Td = ditch flow time
- Tg = gutter flow time
- Tch = channel flow time
- Tp = pipe flow time

(The manual does not print time units for the components; in most cases several components will not apply [SWM §8.2.2.2, p.8-6].)

**Component criteria** [SWM §8.2.2.2, p.8-6 to 8-7]

| Component | Criterion |
|-----------|-----------|
| Overland Flow (To) | Total length of overland flow should not exceed 400 ft except over paved areas; it is assumed some form of concentrated flow occurs within this distance. Surface roughness coefficients and maximum allowable flow lengths are from MSHA Chart 61.1-402.0; To is read from nomograph MSHA-61.1-402.1. See Appendix 8-2. [p.8-6] |
| Swale Flow (Ts) | Manning's equation. See Appendices 8-3 and 8-4 (nomographs, also MSHA Charts 61.1-402.3 and 402.4). [p.8-6 to 8-7] |
| Ditch Flow (Td) | Manning's equation. See Appendices 8-5 and 8-6 (nomographs, also MSHA Charts 61.1-402.5 and 402.6). [p.8-7] |
| Gutter (Tg) | Gutter flow times shall be calculated and verified against MSHA Chart 61.1-402.7. See Appendix 8-7. [p.8-7] |
| Channel Flow (Tch) | Channel flow times in streams determined using Manning's equation with flow at top of bank. [p.8-7] |
| Pipe Flow (Tp) | Manning's equation for full flow depth. [p.8-7] |

#### Trial-and-error procedure for Ts and Td [SWM §8.2.2.2, p.8-7]
1. Tc at point A is known.
2. Assume an average velocity, V, in the ditch or swale and calculate Tc at point B.
3. Use this time to compute the discharge in the ditch; using the appropriate chart read the instantaneous velocity Vi. Calculate the average velocity VA = 75% of Vi.
4. If VA = V, the assumption is correct; continue to the next section. If not, use VA as the next assumption and repeat until VA = V.

```
VA = 0.75 · Vi                            [SWM §8.2.2.2, p.8-7]
```
- VA = average velocity (fps) (units not printed; velocities elsewhere in the section are in fps)
- Vi = instantaneous velocity read from the chart

- Using MSHA Charts 61.1-402.3 through 402.7 to get approximate average velocity shortens the Tc work along existing swales, ditches and curb and gutter with little loss of accuracy [SWM §8.2.2.2, p.8-7].

#### Swale vs. ditch definitions [SWM §8.2.2.2, p.8-7]

| Feature | Definition |
|---------|-----------|
| Swale | V-shaped or bottom width less than 2 ft, side slopes between 2:1 and 4:1 |
| Ditch | Trapezoidal cross section, bottom width 2 ft or greater, side slopes 3:1 or flatter |

- Naming differs between MSHA and MDE: MDE water quality swales are the equivalent of the MSHA criteria for ditches. REQUIRED: if an MDE swale (M-8) for ESDv is used, the MSHA criteria for ditches are used for Tc and velocity calculations [SWM §8.2.2.2, p.8-7]. (MDE / ESD flag.)

#### Swale procedure and n values [SWM §8.2.2.2, p.8-7 to 8-8]
- The two swale flowcharts use Manning's n appropriate for grass (n = 0.06) or paved (n = 0.015) linings [SWM §8.2.2.2, p.8-7].
- PROHIBITED: MSHA swale design criteria may NOT be used as part of ESD sizing criteria, because they do not meet the minimum bottom width criterion of at least 2 feet [SWM §8.2.2.2, p.8-7 to 8-8].

Steps to determine average velocity for a swale [SWM §8.2.2.2, p.8-8]:
1. Determine the drainage area for overland flow to the top of the swale (Ao) and its runoff coefficient (Co).
2. Determine the additional area draining laterally into the swale between top and bottom of its reach (As) and its runoff coefficient (Cs).
3. Average AC product in the reach = (AoCo) + 1/2(AsCs).
4. Using the time at the top of the swale reach (also the overland time), find i5.
5. Compute Q5.
6. Compute the average slope of the swale reach; enter MSHA Charts 61-1-402.3 or 402.4 with this slope and Q5; read the average velocity.
7. Divide the length of the swale reach by the average velocity to give the swale flow time Ts.
8. Tc to the bottom of the swale reach = To + Ts.

```
Q5 = i5 [AoCo + ½(AsCs)]                  [SWM §8.2.2.2, p.8-8]
```
- Q5 = 5-year discharge in the reach (cfs)
- i5 = 5-year rainfall intensity at the time at the top of the swale reach (in/hr) (units implied by §8.2.1)
- Ao, Co = overland drainage area to top of swale (ac) and its runoff coefficient
- As, Cs = lateral area draining into the swale reach (ac) and its runoff coefficient

#### Ditch procedure and n values [SWM §8.2.2.2, p.8-8 to 8-9]
- The two ditch flowcharts use Manning's n for grass (n = 0.04) or paved (n = 0.015) linings, based on a 10-year storm [SWM §8.2.2.2, p.8-8].
- REQUIRED: velocity and depth for the 10-year storm use n = 0.04, consistent with MSHA criteria and not the MDE value [SWM §8.2.2.2, p.8-8].
- REQUIRED: if the "ditch" is used as an ESD device, both the 1- and 10-year storms use n = 0.15. Velocity is determined for the 1-year storm to verify it is less than 1 fps [SWM §8.2.2.2, p.8-8]. The n for the ESD "swale" was obtained from the 2000 Maryland Stormwater Design Manual, Volumes I and II (MDE, 2000 and 2009) [SWM §8.2.2.2, p.8-8].

Steps [SWM §8.2.2.2, p.8-8 to 8-9]:
1. Determine the additional area draining laterally into the ditch between top and bottom of its reach (Ad) and its runoff coefficient (Cd).
2. Average AC product in the reach = (AoCo) + (AsCs) + 1/2(AdCd).
3. Using the time at the top of the ditch reach (also the overland and swale flow time), find i5.
4. Compute Q5.
5. Compute the average slope for the ditch reach and use MSHA Charts 61-1-402.5 or 402.6 with this slope and Q5; read the average velocity.

```
Q5 = i5 [AoCo + (AsCs) + ½(AdCd)]         [SWM §8.2.2.2, p.8-9]
```
- Q5 = 5-year discharge in the reach (cfs)
- i5 = 5-year rainfall intensity at the time at the top of the ditch reach (in/hr)
- Ao, Co and As, Cs = as defined above for the swale
- Ad, Cd = lateral area draining into the ditch reach (ac) and its runoff coefficient

#### Table 8-3 Recommended "n" Values for Use with Chart MSHA-61.1-402.1 [SWM Table 8-3, p.8-9]

| Avg. "N" Values for Rural and Natural Areas — Type of Surface | "n" |
|------|------|
| Cultivated Fields | 0.30 |
| Pasture or Average Grass | 0.40 |
| Woods | 0.50 |

| Paved and Developed Areas — Type of Surface | "n" |
|------|------|
| Paved Surface | 0.02 |
| Commercial or Industrial Development | 0.05 |
| Across average highway pavement and shoulder to surface ditch | 0.10 |

#### Overland sheet flow rules [SWM §8.2.2.2, p.8-9]
- REQUIRED: the entire overland sheet flow time is determined by a single computation; it can be computed in segments. If more than one surface type is in the flow path, compute a weighted "n" proportional to the length of flow over each surface [SWM §8.2.2.2, p.8-9].

**Overland flow length** [SWM §8.2.2.2, p.8-9]

| Surface | Limit |
|---------|-------|
| Erodible | Maximum allowable overland flow length is 400 ft; the design consultant should consider slope and soil type before defining the length |
| Non-erodible | No limit on overland flow length (determined from contours alone); overland flow must never be continued beyond the point at which plans or contours indicate a gutter, swale, or other watercourse |

- The swale/ditch chart method is intended only to save work in determining Tc to the POI. It must not be used as a substitute for Manning's charts when designing or evaluating ditches or swales, since it does not supply instantaneous velocity or depth of flow [SWM §8.2.2.2, p.8-9].

### 8.2.3 Rainfall Intensity [SWM §8.2.3, p.8-10]
- REQUIRED: rainfall intensity for the Rational Method is determined from the rainfall intensity curves table in Appendix 8-8 [SWM §8.2.3, p.8-10].
- Curves cover Tc of 5 minutes to 1 hour for storm frequencies of 1, 2, 5, 10, 50, and 100 years, developed from the latest version of NOAA Atlas 14 (Precipitation Frequency Estimates for Maryland) [SWM §8.2.3, p.8-10].
- "I" depends on the computed Tc and the storm frequency used [SWM §8.2.3, p.8-10].

### 8.2.4 NRCS Method [SWM §8.2.4, p.8-10 to 8-11]
- REQUIRED: the NRCS method is used for open channel designs, road crossing culverts with drainage area exceeding 50 acres, and all bridges [SWM §8.2.4, p.8-10].
- REQUIRED: the Windows version of TR-20 or TR-55 [SWM §8.2.4, p.8-10].

**Criteria that must be observed with TR-55 or TR-20** [SWM §8.2.4, p.8-10 to 8-11]

| Item | Requirement |
|------|-------------|
| A | Sheet flow lengths of 100 ft or less must be used. Maximum value permitted for a developed site is 0.22 hour with a 2-year rainfall amount and dense grass with a slope of 3% or less. The 3% slope must be verifiable and based on proposed grading. [p.8-10] |
| B | Use the most hydrologically representative travel path; e.g., if the site is greater than 80% impervious, do not use 100 ft of sheet flow with grass. May require investigating more than one travel path. [p.8-10] |
| C | When total Tc is less than 6 minutes (0.1 hour), use the 6-minute (0.1 hour) duration. [p.8-10] |
| D | For sheet flow travel time, use the 24-hour rainfall for the 2-year storm of 3.19 inches; maximum "n" is 0.40. For a 100-year floodplain study, use the 24-hour rainfall for the 100-year storm. See PGSCD Pond Safety Reference Manual, p.II-19, for rainfall amounts. [p.8-10] (FEMA / floodplain flag) |
| E | After at most 100 ft, sheet flow concentrates (shallow concentrated flow); velocity estimated with Eq. 8-1 and 8-2 below. [p.8-11] |
| F | Runoff curve number computations must be provided along with a soil group and Master Plan land use shown on a drainage area map (PG County Soil Survey). [p.8-11] |
| G | Indicate on TR-55 or TR-20 output the 10- and 100-year peak discharges at all study points. [p.8-11] |

**Shallow concentrated flow velocity** [SWM §8.2.4 item E, p.8-11]

```
V = 16.1345 S   (Unpaved)    Eq. 8-1      (as printed)
V = 20.3282 S   (Paved)      Eq. 8-2      (as printed)
```
- V = average velocity (fps)
- S = slope of the hydraulic grade line (watercourse slope, ft/ft)
- **Caution:** the manual prints no exponent on S. The TR-55 form it cites is V = k·S^0.5 (k = 16.1345 unpaved, 20.3282 paved); use that form for calculations. [SWM §8.2.4 item E, p.8-11]

The nomograph "Average Velocity for Shallow Channel Flow" from Urban Hydrology for Small Watersheds, TR-55 (June 1986) uses Eq. 8-1 and 8-2 and is still applicable [SWM §8.2.4 item E, p.8-11]. (See Notes on the printed form.)

---

## Key Points / Flags
- Overland flow length 400 ft limit applies except over paved areas (To section, p.8-6) and on erodible surfaces only (p.8-9); non-erodible surfaces have no numeric limit [SWM §8.2.2.2, p.8-6, p.8-9].
- Swale/ditch naming is inverted between MSHA and MDE: an MDE M-8 swale for ESDv is treated with MSHA ditch criteria; MSHA swale criteria are PROHIBITED for ESD sizing [SWM §8.2.2.2, p.8-7 to 8-8].
- Three different n values appear for ditches: 0.04 (grass, 10-year MSHA), 0.015 (paved), and 0.15 (ESD device, 1- and 10-year) [SWM §8.2.2.2, p.8-8].
- Tc component Table 8-3 n values are overland sheet-flow n for chart MSHA-61.1-402.1, not pipe n [SWM Table 8-3, p.8-9]. NRCS sheet flow n is capped at 0.40 [SWM §8.2.4 item D, p.8-10].
- Appendices 8-2 through 8-8 (MSHA charts, rainfall intensity table) are referenced but not in this page range.
- Regulatory flags on these pages: MDE (M-8 swale / ESD criteria, 2000 State Manual); 100-year floodplain study rainfall (FEMA/floodplain) [SWM §8.2.2.2, p.8-7; §8.2.4, p.8-10].

## Cross-manual
- MDOT SHA Highway Drainage Manual: this chapter's Tc material is adapted from it [SWM §8.2.2.2, p.8-6]; MSHA Charts 61.1-402.0 through 402.7 are the nomographs used. See HDM Ch.2 (hydrology) for the Rational Method and Tc.
- FHWA HEC-22: Table 8-2 is taken from HEC-22 [SWM Table 8-2, p.8-5]. See HEC-22 Ch.3 (hydrology) and Ch.4 (roadway/gutter drainage) for the corresponding methods.
- Other external references cited: TR-55 (June 1986) [p.8-11]; 2000 Maryland Stormwater Design Manual Vols. I and II [p.8-8]; PGSCD Pond Safety Reference Manual p.II-19 [p.8-10]; PG County Soil Survey [p.8-2, p.8-11]; NOAA Atlas 14 [p.8-10].

## Notes (PDF vs. spec, and printing quirks)
- Spec says Tc for DA > 2 ac and 10-yr Tc simplification are REQUIRED; the PDF words them as "may be calculated" (p.8-5) and "should be simplified" (p.8-6), so they are not strictly mandatory. The 400 ft overland limit is likewise "should not exceed" on p.8-6 (stated as "maximum allowable" for erodible surfaces on p.8-9).
- Eq. 8-1/8-2 print as `V = 16.1345 S` and `V = 20.3282 S` with no visible exponent in the scan; the TR-55 form is V = k·S^0.5 (k = 16.1345 unpaved, 20.3282 paved). The printed form is reproduced above; not confirmed from the manual itself.
- Table 8-1 Industrial, "Steeper Than 7%" prints `0.70-01.85`; likely typo for 0.70-0.85.
- Table 8-2 lists both "≤ 25-Year 1.00" and "25-Year 1.10" as printed.
- Rational formula prints as `Q = CIA` (uppercase I); the "(cfs" in the Q definition is missing its closing parenthesis.
- Numbering jumps from §8.2.1 to §8.2.1.2; no §8.2.1.1 is printed. The Tc trial-and-error text refers to "Table 1", which is not printed in this range.
