# IS 456 Structural Designer

Single-file RCC design web app to IS 456:2000 (limit state method), built for Boominathan
on 27 December 2026. Open `index.html` in any browser — no build step, works offline.

## Modules (v2 — full set)

- **Cover & effective depth** — exposure condition (mild to extreme) sets nominal cover from
  Table 16 (20/30/45/50/75 mm; columns min 40 mm), checks minimum grade from Table 5
  (M20/M25/M30/M35/M40), and effective depth is calculated: beam d = D − cover − stirrup − bar/2,
  slab d = D − cover − bar/2. Cover stays editable.
- **Beam** — singly/doubly reinforced flexure (Cl. 38, Annex G), shear with Table 19/20
  interpolation, stirrup spacing, bar suggestions, min/max steel (Cl. 26.5.1).
- **One-way slab** — simply supported strip, main + distribution steel, spacing limits,
  slab shear factor k, span/depth check against basic value 20.
- **Column (axial)** — short column Pu = 0.4fck·Ac + 0.67fy·Asc (Cl. 39.3), slenderness,
  minimum eccentricity, steel limits, ties.
- **Development length** — Ld = φ·0.87fy/(4τbd) (Cl. 26.2.1).

Print button produces a PDF report of all modules.

## Not yet included

Combined footing, staircase, retaining wall, structural walls and coupling beams.

## Verification against published design examples (27 Dec 2026 audit)

- STAAD.Pro IS 456 verification, singly reinforced 250×300, cover 30, M20/Fe415,
  Mu=30.26 kN·m, Vu=58.15 kN → Ast = 373 mm² (reference 373), stirrups 8 mm @ 190 (reference 190).
- STAAD.Pro IS 456 verification, doubly reinforced same section, Mu=56.44 kN·m (incl. torsion
  equivalent moment), Vu=117.9 kN → Ast = 767 mm², Asc = 176 mm² (reference 773 / 186, within 5%),
  stirrups 8 mm @ 100 (reference 100). fsc from IS 456 Fig. 23 design curve.
- One-way slab worked example L=4 m, D=150, M25/Fe415, wu=11.625 kN/m² → Ast = 557 mm²/m
  (reference 557), 10 mm @ 140 mm c/c, distribution steel 180 mm²/m.
- Column 400×400, M25/Fe415, Pu=2029 kN → Asc = 1,600 mm² (1.00%), provide 8–16 mm.
- Ld for 16 mm Fe415 in M20 (deformed, tension) = 752 mm ≈ 47φ.
- Distribution-bar spacing limit 5d/300 mm per Amendment 3; column cover min 40 mm (Cl. 26.4.2.1);
  side-face steel warning for beams deeper than 750 mm; bar-fit and peripheral-spacing warnings.

Preliminary design aid only — results must be checked by a qualified structural engineer
before construction use.

## Added in v2 (27 Dec 2026)

- **Beam torsion** (Cl. 41): equivalent shear/moment, closed-hoop spacing.
  Verified: 300×600, M25/Fe415, Mu=150, Vu=120, Tu=30 → Ve=280 kN, Mt=52.9, Me1=202.9 kN·m, Ast=1,152 mm².
- **Two-way slab** (Annex D Table 27, corners free to lift).
  Verified: lx=4.185, ly=6.185, wu=13.875 → Mx=25.0, My=11.4 kN·m/m (reference 25.0 / 11.45).
- **Column + moment**: strain-compatibility interaction by numerical integration (bars on two faces),
  minimum eccentricity included. Default 400×400, M25/Fe415, Pu=1500 kN, Mu=150 kN·m → Asc=2,455 mm² (1.53%), 8–20 mm.
- **Isolated footing** (Cl. 34): area from SBC, bending, one-way + punching shear, Ld check.
  Verified: P=1000 kN, SBC=200, 400×400 column, D=500 → 2.4×2.4 m, punching 0.90/1.25, one-way 0.33/0.30 (warns, as in reference example).
- **Deflection & crack width**: Cl. 23.2.1 span/depth with kt/kc modification factors, Annex F crack width approx.
  Default 6 m SS beam → allowable l/d 22.5 vs actual 11.9, crack width 0.21 mm.
- Still not included: biaxial column bending, slender-column additional
  moments, restrained two-way slab (Table 26), combined/raft footings, staircase, retaining wall.

## Added in v3 (31 Dec 2026)

- **Seismic detailing (IS 13920:2016, Amendments 1–2)**:
  - Beam geometry, minimum/maximum longitudinal steel, moment-reversal steel ratios,
    2d hinge-zone link spacing, capacity-design shear for both sway directions with concrete
    contribution ignored, required/provided link capacity and 135° hook extension.
  - Column minimum size and aspect ratio, longitudinal steel limits,
    strong-column–weak-beam check (ΣMc ≥ 1.4ΣMb), capacity-design shear,
    special confining length lo, amended spacing limit, rectangular-link Ash by both
    expressions, lap zone and hook extension.
  - Beam–column joint effective breadth/area, joint shear demand from beam bars at 1.25fy
    less column shear, confinement-dependent shear strength, joint link requirement and
    exterior-joint anchorage length.
- Verification against published worked examples:
  - Beam 300 × 600 mm, d = 550 mm, M25/Fe500: As,min = 396 mm², As,max = 4,125 mm²,
    hinge zone = 1,100 mm, end-link spacing limit = 96 mm, capacity-design shear = 251.3 kN.
  - Column 450 × 450 mm: ΣMc = 630 ≥ 602 kN·m, capacity shear = 182.4 kN,
    lo = 500 mm, Ash required = 96.1 mm², so 12 mm links at 100 mm satisfy confinement.
  - Joint check uses the same beam/column example data: bj = 450 mm,
    Aej = 202,500 mm², Vj = 1,105.7 kN, demand/capacity = 5.46/7.50 N/mm²
    for a joint confined on all four faces.
- Not included: seismic analysis/loads, structural walls, coupling beams, flat slabs,
  gravity-column provisions, foundations under seismic combinations, and member design
  outside the beam/column/joint detailing checks above.
