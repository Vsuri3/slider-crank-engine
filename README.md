# Slider-crank engine

A small single-cylinder engine modelled in SOLIDWORKS 2026: piston, rings, wrist pin, split connecting rod, crankshaft and split crankcase. 11 different parts, 18 pieces, with a motion study, an exploded view and a toleranced drawing set.

![Cutaway of the engine turning through one revolution](images/motion_one_revolution.gif)

| | |
|---|---|
| Bore x stroke | 50 x 40 mm |
| Rod length, centre to centre | 75 mm |
| Mass (from assigned materials) | 2.23 kg |

## Design choices

- **Split big end and split crankcase.** The crankshaft is one piece, so closed bearings could never be fitted over it. Bolted joints make it possible to assemble.
- **I-beam connecting rod.** Most of the material sits at the edges, where it resists bending best.
- **Hinge mates at the main bearings and crankpin.** They allow rotation only, so the assembly has one free motion: turning the crank.

## Fits

| Joint | Fit | Clearance (mm) |
|---|---|---|
| Piston in cylinder | 49.95 h6 in 50 H7 | 0.050 to 0.091 |
| Main bearings | 25 F7/h6 | 0.020 to 0.054 |
| Rod on crankpin | 22 F7/h6 | 0.020 to 0.054 |
| Wrist pin in rod | 14 G6/h5 | 0.006 to 0.025 |
| Wrist pin in piston | 14 H6/h5 | 0.000 to 0.019 |

## Checks

- No interference at 48 crank angles around a full turn. A deliberately oversized 50.10 mm piston was flagged, which confirms the check works.
- Piston position matches the slider-crank equation, with a stroke of exactly 40 mm.
- The 10 degree sweep data is in [`cad/motion_and_interference_sweep.csv`](cad/motion_and_interference_sweep.csv).

![Exploded view](images/exploded.jpg)

## Files

- `cad/`: SOLIDWORKS 2026 parts, assembly and drawing. Keep them in one folder and open `00_Slider_Crank_Assembly.SLDASM`.
- `drawings/`: the drawing set as a PDF.
- `images/`: renders and the animation.

To see it move, switch to the **Cutaway** configuration and play the **Crank at 30 rpm** motion study. The exploded view is in the **Default** configuration.

## Limits

This is a CAD study, not a running engine. It has no stress analysis, cylinder head, valves or oil system, and bolt threads and crankshaft fillets aren't modelled. The drawings show functional dimensions only.
