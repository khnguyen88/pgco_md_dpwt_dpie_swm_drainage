# HDM Ch.5 — References & Design Aids (Table 5-4 Kb, Figures 5-9 to 5-17)
**Source:** `docs/manuals/MDOTSHADrainageManual.pdf`
**Pages:** 5-31 to 5-43 (PDF pages 169–181)

## Overview
This slice closes Chapter 5. §5.6 lists the references behind the chapter (notably the 2009 3rd-edition HEC-22, not the 2024 4th edition). §5.7 collects the design aids used for storm drain hydraulics. These are the Table 5-4 bend/junction loss coefficients (Kb), three head-loss charts (Figs 5-9 to 5-11), access-hole benching and channelization sketches (Figs 5-12 to 5-14), and three blank plan-sheet forms for inlet spacing, storm sewer design and hydraulic gradient (Figs 5-15 to 5-17). Table 5-4 is the primary lookup for the structure loss equation (Eq. 5.19, see `ch05d_hgl_analysis_roadway.md`). No new equations are introduced in this range. The design aids depend on Eqs 5.15–5.19 from Parts 1–4.

## §5.6 References [HDM §5.6, p.5-31]
- AASHTO. *AASHTO Drainage Manual, 1st Edition.* Technical Committee on Hydrology and Hydraulics, Washington DC, 2014.
- AASHTO. *A Policy on Geometric Design of Highways and Streets, 7th Edition.* Technical Committee on Geometric Design, Washington DC, 2018.
- FHWA. *Highway Noise Barrier Design Handbook,* FHWA-EP-00-005, 2000.
- FHWA. *Urban Drainage Design Manual,* Hydraulic Engineering Circular No. 22, **3rd Edition, FHWA-NHI-10-009, 2009.**
- MDOT SHA Office of Structures. *Manual for Hydrologic and Hydraulic Design,* 2020.
- MDOT SHA Office of Construction. *Utility Manual,* 2021.
- NCHRP Research Results Digest No. 243: *Proposed Design Guidelines for Reducing Hydroplaning on New and Rehabilitated Pavements.* NCHRP/TRB, 1999.

## §5.7 Design Aids — Index and Legacy Numbering [HDM §5.7, p.5-32]
The manual states these aids are "required for the hydraulic design of culverts". This is a carry-over wording error, since the content is storm drain design.

| Item | Title (as listed on p.5-32) | Legacy ID |
|------|-----------------------------|-----------|
| Table 5-4 | Kb Values | Formerly SHA-61.1-408.0 |
| Fig. 5-9 | Head Losses in Inlets | Formerly SHA-61.1-408.1 |
| Fig. 5-10 | Head Losses in Manholes | Formerly SHA-61.1-408.2 |
| Fig. 5-11 | Head Losses in Bend Structures (chart title: "Bends/Elbows") | Formerly SHA-61.1-408.3 |
| Fig. 5-12 | Access Hole Benching Methods | none listed |
| Fig. 5-13 | listed as "Round Structure Channelization" | none listed |
| Fig. 5-14 | listed as "Square/Rectangular Structure Channelization" | none listed |
| Fig. 5-15 | Inlet Spacing (form) | Formerly SHA-61.1-491 |
| Fig. 5-16 | Storm Sewer Design (form) | Formerly SHA-61.1-492 |
| Fig. 5-17 | Hydraulic Gradient for Storm Sewers (form) | Formerly SHA-61.1-493 |

Legacy SHA-61.1-xxx numbers may still appear on older plan sheets and in review of existing plans.

**Discrepancy:** the p.5-32 list gives Fig. 5-13 as Round and Fig. 5-14 as Square/Rectangular. The actual figure captions are **Fig. 5-13 = Square Structure Channelization Sketches (p.5-39)** and **Fig. 5-14 = Round Structure Channelization Sketches (p.5-40)**. This summary follows the captions.

## Table 5-4: Kb Values (verbatim) [HDM Table 5-4, p.5-33 to 5-34]
Kb is the bend/junction loss coefficient used with velocity head in the structure head-loss calculation (Eq. 5.19). Select the column that matches the structure type (Inlet, Manhole, or Bend Structure). The Inlet column is higher than the Manhole column at every angle.

Sources (note under table, p.5-34):
- **Inlets:** Kb derived from AASHTO Volume 2, Chapter 13, Table 13-5
- **Manhole:** Kb derived from AASHTO Volume 2, Chapter 13, Table 13-5
- **Bends:** Kb derived from APWA Special Report No. 49, 1981

The printed table is a two-bank layout. Angles 0–26 are on p.5-33 left and 27–45 are on p.5-34 left. Angles 46–71 are on p.5-33 right and 72–90 are on p.5-34 right. It is reproduced below as one list. The light-green rows in the PDF are blank spacer bands after every fifth angle, not missing data. A value is given for every whole degree.

| Angle (°) | Inlet | Manhole | Bend Structure |
|----------:|------:|--------:|---------------:|
| 0 | 0.50 | 0.15 | 0.00 |
| 1 | 0.51 | 0.16 | 0.00 |
| 2 | 0.51 | 0.18 | 0.01 |
| 3 | 0.53 | 0.19 | 0.01 |
| 4 | 0.54 | 0.20 | 0.02 |
| 5 | 0.54 | 0.22 | 0.02 |
| 6 | 0.55 | 0.23 | 0.03 |
| 7 | 0.56 | 0.24 | 0.03 |
| 8 | 0.57 | 0.26 | 0.04 |
| 9 | 0.58 | 0.27 | 0.04 |
| 10 | 0.59 | 0.28 | 0.04 |
| 11 | 0.60 | 0.30 | 0.05 |
| 12 | 0.61 | 0.31 | 0.05 |
| 13 | 0.62 | 0.32 | 0.06 |
| 14 | 0.62 | 0.34 | 0.06 |
| 15 | 0.63 | 0.35 | 0.07 |
| 16 | 0.64 | 0.36 | 0.07 |
| 17 | 0.65 | 0.38 | 0.08 |
| 18 | 0.66 | 0.39 | 0.08 |
| 19 | 0.67 | 0.40 | 0.08 |
| 20 | 0.68 | 0.42 | 0.09 |
| 21 | 0.69 | 0.43 | 0.09 |
| 22 | 0.70 | 0.44 | 0.10 |
| 23 | 0.71 | 0.46 | 0.10 |
| 24 | 0.73 | 0.47 | 0.11 |
| 25 | 0.74 | 0.48 | 0.11 |
| 26 | 0.76 | 0.50 | 0.11 |
| 27 | 0.78 | 0.51 | 0.12 |
| 28 | 0.80 | 0.52 | 0.12 |
| 29 | 0.82 | 0.54 | 0.12 |
| 30 | 0.83 | 0.55 | 0.13 |
| 31 | 0.85 | 0.56 | 0.13 |
| 32 | 0.87 | 0.58 | 0.13 |
| 33 | 0.89 | 0.59 | 0.14 |
| 34 | 0.90 | 0.60 | 0.14 |
| 35 | 0.92 | 0.62 | 0.14 |
| 36 | 0.94 | 0.63 | 0.15 |
| 37 | 0.96 | 0.64 | 0.15 |
| 38 | 0.98 | 0.66 | 0.15 |
| 39 | 0.99 | 0.67 | 0.16 |
| 40 | 1.01 | 0.68 | 0.16 |
| 41 | 1.03 | 0.70 | 0.16 |
| 42 | 1.05 | 0.71 | 0.17 |
| 43 | 1.06 | 0.72 | 0.17 |
| 44 | 1.08 | 0.74 | 0.17 |
| 45 | 1.10 | 0.75 | 0.18 |
| 46 | 1.11 | 0.76 | 0.18 |
| 47 | 1.12 | 0.76 | 0.18 |
| 48 | 1.13 | 0.77 | 0.18 |
| 49 | 1.14 | 0.78 | 0.19 |
| 50 | 1.15 | 0.78 | 0.19 |
| 51 | 1.16 | 0.79 | 0.19 |
| 52 | 1.17 | 0.80 | 0.19 |
| 53 | 1.18 | 0.80 | 0.20 |
| 54 | 1.19 | 0.81 | 0.20 |
| 55 | 1.20 | 0.82 | 0.20 |
| 56 | 1.21 | 0.82 | 0.20 |
| 57 | 1.22 | 0.83 | 0.21 |
| 58 | 1.23 | 0.84 | 0.21 |
| 59 | 1.24 | 0.84 | 0.21 |
| 60 | 1.25 | 0.85 | 0.21 |
| 61 | 1.26 | 0.86 | 0.21 |
| 62 | 1.27 | 0.86 | 0.22 |
| 63 | 1.28 | 0.87 | 0.22 |
| 64 | 1.28 | 0.87 | 0.22 |
| 65 | 1.29 | 0.88 | 0.22 |
| 66 | 1.30 | 0.88 | 0.22 |
| 67 | 1.31 | 0.89 | 0.22 |
| 68 | 1.32 | 0.89 | 0.22 |
| 69 | 1.33 | 0.90 | 0.22 |
| 70 | 1.33 | 0.90 | 0.23 |
| 71 | 1.34 | 0.91 | 0.23 |
| 72 | 1.35 | 0.91 | 0.23 |
| 73 | 1.36 | 0.92 | 0.23 |
| 74 | 1.37 | 0.92 | 0.23 |
| 75 | 1.38 | 0.93 | 0.23 |
| 76 | 1.38 | 0.93 | 0.23 |
| 77 | 1.39 | 0.94 | 0.23 |
| 78 | 1.40 | 0.94 | 0.24 |
| 79 | 1.41 | 0.95 | 0.24 |
| 80 | 1.42 | 0.95 | 0.24 |
| 81 | 1.43 | 0.96 | 0.24 |
| 82 | 1.43 | 0.96 | 0.24 |
| 83 | 1.44 | 0.97 | 0.24 |
| 84 | 1.45 | 0.97 | 0.24 |
| 85 | 1.46 | 0.98 | 0.24 |
| 86 | 1.47 | 0.98 | 0.25 |
| 87 | 1.48 | 0.99 | 0.25 |
| 88 | 1.48 | 0.99 | 0.25 |
| 89 | 1.49 | 1.00 | 0.25 |
| 90 | 1.50 | 1.00 | 0.25 |

**Anchor values:** 0° gives Inlet 0.50, Manhole 0.15, Bend 0.00. 45° gives 1.10 / 0.75 / 0.18. 90° gives 1.50 / 1.00 / 0.25.

## Head-Loss Charts (Figs 5-9, 5-10, 5-11)
All three charts plot head loss (ft) on the y-axis against downstream velocity V (ft/s) on the x-axis, 0–20 ft/s. Each curve is a parabola, hb = Kb · V²/2g. The charts are graphical solutions of the same relationship as Table 5-4 and Eq. 5.19. The curves are not reproduced here, so read the chart image at the cited page. Values quoted from curve endpoints are approximate chart readings, not printed values.

```
hb = Kb · V²/2g      hb = head loss (ft) | Kb = Table 5-4 coefficient | V = downstream velocity (ft/s)
V²/2g at V = 10 ft/s = 1.55 ft   (g = 32.2 ft/s²)
```

- **Fig. 5-9 Head Losses in Inlets [HDM Fig. 5-9, p.5-35].** The y-axis runs 0–10 ft. Curves are Straight Run, 22½°, 45°, 60° and 90° bends. Use: enter at V on the x-axis, go up to the bend curve, then read head loss on the left. The worked example on the chart uses a 90° bend with Kb = 1.50 (Table 5-4 Inlet column) and V = 10 ft/s, so V²/2g = 1.55 ft and head loss = 1.50 × 1.55 = **2.33 ft**. At V = 20 ft/s the 90° curve reaches about 9.3 ft.
- **Fig. 5-10 Head Losses in Manholes [HDM Fig. 5-10, p.5-36].** The y-axis runs 0–7 ft. The same five curves apply (Straight Run, 22½°, 45°, 60°, 90°). The example is a 90° bend at V = 10 ft/s, giving head loss = **1.55 ft** (Manhole Kb = 1.00 × 1.55). At V = 20 ft/s the 90° curve reaches about 6.2 ft and the straight run about 0.9 ft.
- **Fig. 5-11 Head Losses in Bends/Elbows, R = 2½ × pipe diameter [HDM Fig. 5-11, p.5-37].** The y-axis runs 0–2 ft. Four curves are shown (22½°, 45°, 60°, 90°), with no straight-run curve. The example is a 90° bend at V = 10 ft/s, giving head loss = **0.39 ft** (Bend Structure Kb = 0.25 × 1.55). The chart title fixes bend radius at 2½ pipe diameters, so it is valid only for bends built to that radius (the minimum bend radius is covered in §5.3.7, Part 3). p.5-32 calls this chart "Head Losses in Bend Structures". It applies to a bend in the pipe or structure, not to a manhole or inlet junction.

## Access Hole Benching Methods (Fig. 5-12) [HDM Fig. 5-12, p.5-38]
The figure is a set of five cross-sections of a structure with a pipe passing through. The panels are lettered a, b, c, e, f (there is no "d" in the original).
- (a) **Depressed**: floor below the pipe invert, no benching.
- (b) **Flat**: a thin flat floor fill up to about the pipe invert.
- (c) **Half Benching**: bench fill rises to about the pipe springline (mid-height), with the lower half of the pipe exposed.
- (e) **Full Benching**: bench fill rises above the pipe springline, with a shaped channel around the pipe.
- (f) **Improved**: bench fill is shaped and carried up higher around the pipe than in (e).

No dimensions or requirement text are printed with the figure on these pages. The half-benching minimum for structures with two or more pipe connections comes from §5.3.6 (Part 3). It is not stated on pp.5-31 to 5-43, so verify it against that section.

## Structure Channelization (Figs 5-13, 5-14)
Both figures are plan views of four typical flow arrangements. In the Square/Rectangular figure these are a 90° bend, a Y-junction (two inflows merging to one outlet), and two multi-pipe layouts with pipes entering on several sides. The same four arrangements are drawn on a round precast manhole base in Fig. 5-14. Both figures carry the same note: *"Smooth transition required between pipe and channel – typical."*

Channel Lining Notes (both figures):
1. Mix No. 2 concrete or brick channel shall be provided in the field and shall slope 2 in. per foot toward the outlet, or as directed by the Engineer.
2. Width of channel shall match inside diameter of incoming and outgoing pipes; blend channel lining for smooth contour between pipes.
3. All invert elevations shall be as shown on the contract drawings.

- **Fig. 5-13 Square Structure Channelization Sketches [HDM Fig. 5-13, p.5-39].** Titled "Plan of Typical Channelization of Square and Rectangular Storm Drain Structures". The base is labeled "Square or Rectangular Structure Base – Typical".
- **Fig. 5-14 Round Structure Channelization Sketches [HDM Fig. 5-14, p.5-40].** Titled "Plan of Typical Channelization of Round Storm Drain Structures". The base is labeled "Precast Manhole Base – Typical".

## Design Forms (Figs 5-15, 5-16, 5-17)
These are blank MDOT SHA forms. Each has Date, Page __ of __, Contract, Project, Designed By and Checked By fields. Fig. 5-15 has about 20 blank rows, Fig. 5-16 about 15 and Fig. 5-17 about 20.

**Fig. 5-15 Inlet Spacing [HDM Fig. 5-15, p.5-41].** Columns:
- Inlet #
- Station and Offset
- A Area (ac.)
- CA
- Bypass CA
- Total CA
- Tc (min.)
- I2 (in./hr.)
- Q2 (cfs)
- Inlet Type
- Sx (ft./ft.)
- Street Grade (ft./ft.)
- T Spread (ft.)
- L (ft.)
- Pickup %
- Bypass CA
- To Inlet #
- Remarks

**Fig. 5-16 Storm Sewer Design [HDM Fig. 5-16, p.5-42].** Extra header fields are Rainfall Factor, Return Period, and a "____ Year Runoff" band. Columns:
- Structure: From, To
- Contributing Area: C, A Area (ac.), Δ CA, Σ A, ΣCA
- Runoff: tc Time Conc. (min.), i Rainfall Intens. (in./hr.), Q (cfs)
- Pipe: Size (in), Type, n Manning's Coef., So Slope (%), Vo Vel. (fps), L Length (ft.), tt Travel Time (min.), Capac. Full (cfs)
- Remarks
- Structure Type

**Fig. 5-17 Hydraulic Gradient [HDM Fig. 5-17, p.5-43].** Extra header fields are Rainfall Factor and Return Period. Columns:
- Structure: From, To
- Design Storm Runoff: ΣCA, tc Time Conc. (min.), i Rainfall Intens. (in./hr.), Q (cfs)
- Pipe: Size (in), Type, n Manning's Coef., So Slope (%), Sf Slope (%), Vf Vel. (fps), L Length (ft.), dn Normal Depth (ft), Kb Bend Coeff.
- Hydraulic Gradient: Description of Loss, Elevation

The Kb Bend Coeff. column is filled from Table 5-4.

## Allowable / Required / Prohibited Summary
- **REQUIRED** — Channel lining: Mix No. 2 concrete or brick, sloped 2 in./ft toward outlet, or as directed by the Engineer [HDM Figs 5-13/5-14 notes, p.5-39 and 5-40].
- **REQUIRED** — Channel width matches inside diameter of incoming and outgoing pipes, blended smoothly between pipes [HDM Figs 5-13/5-14, p.5-39 and 5-40].
- **REQUIRED** — Smooth transition between pipe and channel [HDM Figs 5-13/5-14, p.5-39 and 5-40].
- **REQUIRED** — All invert elevations shown on the contract drawings [HDM Figs 5-13/5-14, p.5-39 and 5-40].
- **Forms (per spec, from earlier sections):** use Fig. 5-15 for inlet spacing (§5.3.3.D), Fig. 5-16 for storm sewer design (§5.3.4.B) and Fig. 5-17 for hydraulic gradient (§5.4.1.A), or an HHD-approved substitute. The pp.5-31 to 5-43 text itself only lists the forms as design aids and does not state this requirement.
- **Per spec, not printed on these pages:** half benching is the minimum for structures with two or more pipe connections (§5.3.6; Fig. 5-12 panel c).
- **PROHIBITED / ALLOWABLE statements:** none appear on pp.5-31 to 5-43.

## Cross-Manual Notes
- **HEC-22:** HDM cites the **3rd Edition (2009), FHWA-NHI-10-009**. The 4th Edition (FHWA-HIF-24-006, 2024) may revise manhole loss factors, but HDM Ch.5 does not adopt it. The HEC-22 manhole loss method (Eq. 5.20 with correction factors) is an alternative to Table 5-4. See `ch05d_hgl_analysis_roadway.md` and `docs/knowledge/hec22_ref.md`.
- **AASHTO Drainage Manual (2014), Vol. 2, Ch. 13, Table 13-5:** origin of the Inlet and Manhole Kb columns. **APWA Special Report No. 49 (1981):** origin of the Bend Structure Kb column.
- **HDM Ch.4:** culvert and pipe material guidance. **MDOT SHA Book of Standards:** structure and precast base details related to Fig. 5-12.
- **PGCo SWM Ch.8:** compare the county's storm drain loss coefficient guidance with Table 5-4 when both apply, and flag any difference.

## Key Points / Notes
- **Column selection matters.** Pick Inlet, Manhole or Bend Structure to match the structure being analyzed. Inlet Kb is 0.50 vs 0.15 at 0° and 1.50 vs 1.00 at 90°, compared with Manhole.
- **Bend Structure column vs Fig. 5-11.** Table 5-4 "Bend Structure" is a structure with a bend. Fig. 5-11 covers pipe bends at R = 2½ D. Do not mix the two.
- **Chart check.** The three chart examples agree with Table 5-4 at 90° and V = 10 ft/s: 1.50 × 1.55 = 2.33 ft, 1.00 × 1.55 = 1.55 ft and 0.25 × 1.55 = 0.39 ft.
- **Spacer rows.** The green blank rows in Table 5-4 are layout only.
- **Legacy references.** The SHA-61.1-408.x and -49x numbers on p.5-32 are useful when reviewing older plan sets.
- **Possible tag reversal.** The p.5-32 list swaps the Fig. 5-13 and 5-14 titles relative to the captions (see above).
