# Product Manifest

64 products, 11 categories, 22 brands.

Dimensions are the product Width × Height × Depth stored in the `.moz`, in millimeters,
taken from the manufacturer's spec sheet — or, for a manufacturer's own 3D model, the
model's measured envelope, checked against every published overall dimension. Since
v1.4.16, a manufacturer's model that misses any printed size is rebuilt from the spec
sheet instead (*authored from spec*). Products added earlier that still ship a
manufacturer's model as drawn list their differences in the changelog; size openings from
the spec sheet. A model is scaled only to correct a uniform units or export error. Mozaik displays the dimensions in your job's units and scales the model to these
numbers.
All products are fixed-size (`WStretch/HStretch/DStretch = False`) and carry a SketchUp
model (`UseSUModel=1`).

**Model source** is either *authored from spec* — built in SketchUp to the spec-sheet
dimensions — or *manufacturer model* — the manufacturer's own published 3D geometry,
re-anchored or unit-corrected to Mozaik's axes but not remodeled. Manufacturer models
remain their manufacturers' property (see [LICENSE](LICENSE)); a manufacturer who wants
a file removed can open an issue and it comes out.

Every product's manufacturer spec sheet is in [specs/](specs/) under the same
name; per-file sources and verification notes in [specs/SOURCES.md](specs/SOURCES.md).

| Product | Category | W × H × D (mm) | Model source | Spec sheet |
|---|---|---|---|---|
| Bosch NITP660UC Induction Cooktop 36 | Cooktops + Rangetops | 940 × 86.94 × 540 | authored from spec (SketchUp script); origin at the countertop top; the see-through box under the glass is the cut-out keep-clear zone, not the body | ✓ |
| Fisher Paykel CI365DTB4 Induction Cooktop 36 | Cooktops + Rangetops | 899 × 86 × 530 | authored from spec (SketchUp script); origin at the countertop top; the box under the glass is the printed 80 mm depth below the counter, including the junction box | ✓ |
| Fulgor F6IRT485GS1 Rangetop 48 | Cooktops + Rangetops | 1216 × 187 × 743.8 | manufacturer model (vendor 3D files, repackaged) | ✓ |
| Bosch SHV9PCM3N Dishwasher 24 | Dishwashers | 598 × 860 × 585 | authored from spec (SketchUp script), measured details from Bosch's CAD file; no panel or handle; drawn at the lowest height | ✓ |
| Fisher Paykel DW24UT2I2 Dishwasher 24 | Dishwashers | 597 × 857 × 554 | authored from spec (SketchUp script), measured details from Fisher & Paykel's 2D CAD file; no panel or handle; drawn at the lowest height | ✓ |
| Miele G 5006 U Dishwasher 24 | Dishwashers | 598 × 845 × 573 | manufacturer model (miele.ca CAD/BIM download, IFC); 10 mm under Miele's 855–920 installed range, size the niche from the spec sheet | ✓ (+ product sheet) |
| Samsung DW80CG4021SR Dishwasher | Dishwashers | 603.25 × 857.25 × 683 | authored from spec (SketchUp script) | ✓ |
| Brizo 61363LF Beverage Faucet | Faucets | 88.9 × 246.68 × 162.33 | manufacturer model (brizo.com / BIMsmith) | ✓ |
| Brizo 64063LF Kitchen Faucet | Faucets | 142.08 × 373.26 × 270.62 | manufacturer model (brizo.com / BIMsmith) | ✓ |
| Brizo T65875LF Lav Faucet | Faucets | 327.02 × 68.15 × 226.52 | manufacturer model (brizo.com / BIMsmith), turned to hang on the wall, lever handles only; origin at the valve centre line on the wall face | ✓ |
| Pfister GT529-BIB Brislin | Faucets | 87.31 × 379.41 × 250.29 | authored from spec (SketchUp script) | ✓ |
| Pfister GT72-TNTBG Tenet | Faucets | 119.06 × 304.8 × 180.66 | authored from spec (SketchUp script) | ✓ |
| Pfister LG42-PFM0BG Pfirst Modern | Faucets | 42.86 × 144.46 × 163.51 | authored from spec (SketchUp script) | ✓ |
| Signature SHXCRA102ZSS Faucet | Faucets | 106.36 × 400.04 × 242.76 | authored from spec (SketchUp script); Signature Hardware publishes no 3D model | ✓ |
| Bosch HUI36253UC Hood Insert 36 | Hoods | 841.95 × 329.66 × 269.93 | manufacturer model (bosch-home.com trade CAD, SketchUp); origin at the top of the trim flange (the hood's underside) | ✓ |
| Best HBC163ESS Ceiling Hood 63 | Hoods | 1612.9 × 355.6 × 700.09 | authored from spec (SketchUp script) | ✓ |
| Miele DA 6891 Downdraft 36 | Hoods | 914 × 683.9 × 361.4 | manufacturer model (mieleusa.com CAD/BIM download, IFC) | ✓ (+ flush mount) |
| Miele DA 6891 Downdraft 36 (blower at back) | Hoods | 915 × 652 × 364 | authored from spec (SketchUp script) — Miele's rear-mount blower configuration | ✓ (shares the DA 6891 sheets) |
| Lynx L30AGSS Asado Cooktop | Outdoor Cooking | 762 × 342.9 × 708.02 | authored from spec (SketchUp script) | ✓ |
| Lynx L36TR Grill 36 | Outdoor Cooking | 914.4 × 628.65 × 644.52 | authored from spec (SketchUp script) | ✓ |
| Lynx LPB Power Burner | Outdoor Cooking | 508 × 282.58 × 658.81 | authored from spec (SketchUp script) | ✓ |
| Bosch HBLP651UC Double Oven 30 | Ovens | 755 × 1323 × 676 | manufacturer model (bosch-home.com CAD file, SketchUp); origin at the chassis bottom (the cut-out floor), front trim strip 5 mm below | ✓ |
| Fisher Paykel OB30SDPTDB1 Wall Oven 30 | Ovens | 760 × 690 × 651 | authored from spec (SketchUp script); handle bar and dial taken from Fisher & Paykel's model | ✓ |
| GE Monogram ZTDX1FPSNSS Double Oven | Ovens | 755.65 × 1300.16 × 706.44 | authored from spec (SketchUp script) | ✓ |
| KitchenAid KMBD104G Microwave Drawer 24 | Ovens | 606.42 × 406.4 × 590.55 | authored from spec (SketchUp script); control strip and window scaled from the product photo; front drawn 7/32 in below the opening floor, derived because the guide's printed 3/4 in does not fit | ✓ (+ installation guide) |
| LG MK2030NBD Microwave Trim Kit 30 | Ovens | 754.86 × 484.19 × 27.78 | authored from spec (SketchUp script); the trim frame only, without the microwave; window position read from LG's photo | ✓ |
| Miele H 7580 BP Wall Oven 30 | Ovens | 757 × 727 × 688 | manufacturer model (mieleusa.com CAD/BIM download, IFC) | ✓ |
| Miele H 7640 BM Speed Oven 24 | Ovens | 595 × 455 × 620.3 | manufacturer model (mieleusa.com CAD/BIM download, IFC) | ✓ |
| Thermador PO302W Double Oven 30 | Ovens | 755.65 × 1322.39 × 688.98 | authored from spec (SketchUp script) | ✓ |
| Wolf CSO24TE Steam Oven | Ovens | 597 × 454 × 610 | authored from spec (SketchUp script); handle, window and display taken from Wolf's model | ✓ (+ flush inset) |
| Wolf CSO3050PE Steam Oven | Ovens | 759 × 454 × 655 | authored from spec (SketchUp script); handle, window and display taken from Wolf's model | ✓ (+ flush inset) |
| Wolf DO3050PE Double Oven 30 | Ovens | 759 × 1292 × 670 | authored from spec (SketchUp script); handles, windows and display taken from Wolf's model | ✓ (+ flush inset) |
| Wolf MD30PE Microwave Drawer 30 | Ovens | 758.82 × 384.18 × 590.55 | authored from spec (SketchUp script); window and control strip scaled from Wolf's photo | ✓ (+ flush inset) |
| Wolf SO3050PE Wall Oven | Ovens | 759 × 724 × 670 | authored from spec (SketchUp script); handle, window and display taken from Wolf's model | ✓ (+ flush inset) |
| Fulgor F6PGR304S2 Range 30 | Ranges | 758 × 923.89 × 753.68 | manufacturer model (fulgor-milano.com CAD files, SketchUp); shown with the 1" island trim | ✓ |
| Bosch B30IB100SP Refrigerator 30 | Refrigeration | 756 × 2126.66 × 615.38 | manufacturer model (bosch-home.com CAD file, OBJ); panel-ready, no panels or handles | ✓ |
| Bosch B36CL80ENS Refrigerator 36 | Refrigeration | 910.35 × 1821.65 × 704.61 | manufacturer model (bosch-home.com CAD file, SketchUp), stainless texture applied; size openings from the spec sheet (905 × 1830) | ✓ |
| Electrolux EI24WC15VS Wine Cooler 24 | Refrigeration | 604.84 × 865.19 × 654.05 | authored from spec (SketchUp script) | ✓ |
| Fisher Paykel RS36A80J1 N Refrigerator 36 | Refrigeration | 890 × 2028 × 603 | authored from spec (SketchUp script), measured details from Fisher & Paykel's model; panel-ready, no panels or handles | ✓ |
| Samsung RF70F27SER Refrigerator | Refrigeration | 908.05 × 1778 × 806.45 | authored from spec (SketchUp script) | ✓ |
| Samsung RF70H30GER Refrigerator | Refrigeration | 911.225 × 1784.35 × 863.6 | authored from spec (SketchUp script) | ✓ |
| SubZero DEC1850FIL Freezer 18 | Refrigeration | 457.2 × 2133.6 × 609.6 | authored from spec (SketchUp script) | ✓ |
| SubZero DEC3650RIDL Fridge 36 | Refrigeration | 914 × 2134 × 664.6 | manufacturer model (subzero-wolf.com) | ✓ |
| SubZero DEC3650RIDR Fridge 36 | Refrigeration | 914 × 2134 × 664.6 | manufacturer model (subzero-wolf.com) | ✓ |
| Brizo 81392 Raincan 12 | Showers | 298.45 × 60.33 × 298.45 | manufacturer model (brizo.com / BIMsmith) | ✓ |
| Brizo 87292 Shower Head 5 | Showers | 127 × 98.42 × 127 | manufacturer model (brizo.com / BIMsmith) | ✓ |
| Brizo 88775 Hand Shower Slide Bar | Showers | 363.32 × 969 × 93.85 | manufacturer model (brizo.com / BIMsmith) | ✓ |
| Brizo 88875 Hand Shower Wall | Showers | 231.88 × 894 × 126.49 | manufacturer model (brizo.com / BIMsmith) | ✓ |
| Brizo 8GE-TSG15 Steam Generator | Showers | 292.1 × 434.54 × 647.7 | manufacturer model (brizo.com / BIMsmith) | ✓ |
| Brizo BSS-Odin Diverter Trim | Showers | 120 × 120.29 × 104 | manufacturer model (brizo.com / BIMsmith) | ✓ |
| AmeriSink AS1126 | Sinks | 797 × 138.2 × 471 | authored from spec (SketchUp script) | ✓ |
| AmeriSink AS1136 | Sinks | 394 × 138.2 × 450 | authored from spec (SketchUp script) | ✓ |
| AmeriSink AS240A | Sinks | 495.3 × 146.05 × 355.6 | authored from spec (SketchUp script) | ✓ |
| Kohler K-2882 Undermount Lav | Sinks | 503.31 × 172 × 396.51 | manufacturer model (kohler.com CAD) | ✓ |
| Kohler K-8998 P-Trap | Sinks | 76.78 × 152.6 × 323.47 | manufacturer model (techcomm.kohler.com CAD, SketchUp), turned so the wall flange faces the back; origin at the arm centre line on the wall flange | ✓ |
| Kohler K-9000 P-Trap | Sinks | 76.2 × 170.61 × 273.05 | manufacturer model (techcomm.kohler.com CAD, SketchUp), shifted only; origin at the arm centre line on the wall flange | ✓ |
| NOZLOO NZ-105W3020 Farmhouse Sink 30 | Sinks | 762 × 254 × 508 | authored from spec (SketchUp script); apron groove, drain hole, ledge rails, corner radii and wall taper not dimensioned by NOZLOO, so omitted; origin at the rim top, for undermount-style setting | ✓ |
| Ruvati RVH8310 Pantry Sink | Sinks | 762 × 255.59 × 482.6 | authored from spec (SketchUp script) | ✓ |
| Ruvati RVH8542ST Bar Sink | Sinks | 558.8 × 255.59 × 457.2 | authored from spec (SketchUp script) | ✓ |
| Ruvati RVH8555 Workstation Sink | Sinks | 1447.8 × 252.41 × 482.6 | authored from spec (SketchUp script) | ✓ |
| Ruvati RVH8555 Workstation Sink (drain left) | Sinks | 1447.8 × 252.41 × 482.6 | authored from spec (SketchUp script) — the RVH8555 turned end for end, drain at the left end | ✓ (shares the RVH8555 sheet) |
| Ruvati RVQ6290 Outdoor Sink | Sinks | 742.95 × 342.9 × 508 | authored from spec (SketchUp script) | ✓ |
| Sterling S995-0 Utility Sink | Sinks | 634.89 × 332.9 × 559.05 | manufacturer model (techcomm.kohler.com CAD, SketchUp), optional drain strainer removed; origin at the rim top, for undermounting | ✓ |
| Kohler K-26071-LA Tub 60 | Tubs | 1524 × 539.75 × 812.8 | manufacturer model (kohler.com CAD) | ✓ |
