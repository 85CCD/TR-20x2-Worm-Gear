# TR 20x2 Worm Gear (z=40) – Lathe Position Sensor

A 3D-printed 40-tooth worm gear designed to mesh directly with a steel **TR 20x2 trapezoidal leadscrew** on a lathe (carriage / cross-slide feed).

## Goal
This gear is part of a position-tracking setup for the lathe's tool post carriage (left/right movement). It drives a rotary sensor/encoder that counts revolutions along the leadscrew. Because it only turns a sensor with virtually no mechanical load or torque, an FDM-printed gear is more than sufficient.

## Specifications
| Parameter | Value |
| :--- | :--- |
| **Drive screw** | TR 20x2 trapezoidal thread (right-hand, 2 mm pitch) |
| **Teeth ($z$)** | 40 |
| **Outer diameter** | Ø 27.3 mm |
| **Pitch diameter** | Ø 26.7 mm |
| **Root diameter** | Ø 24.2 mm |
| **Bore diameter** | Ø 10.0 mm |
| **Face width** | 10.0 mm |
| **Center distance to screw** | 22.23 mm (22.35 mm incl. print clearance) |
| **Throat radius** | R 10.15 mm |

## Why not just hob it on the lathe with a tap?
If you're wondering *"you have a lathe, why not just chuck up a tap and free-hob a worm gear?"* — check out Artisan Makes' breakdown: [Making Worm Gears With Taps - BUSTED](https://www.youtube.com/watch?v=wh-0dz6tK3M).

In short:
* Standard thread taps aren't module-based (they don't factor in `pi`), so the tooth spacing is driven by the pitch circle circumference rather than standard gear formulas.
* Free-hobbing with a tap produces the wrong tooth profile and pressure angle (e.g., 30° for a standard V-thread instead of 20°), which leads to thin, pointy tips and excessive rubbing.
* A trapezoidal profile is closer (around 15° pressure angle), but the flat widths and tooth geometry are still off.
* For a zero-load sensor pickup like this, 3D printing the exact Boolean-cut TR 20x2 geometry is faster, repeatable, and matches the leadscrew directly without ruining a blank.


## CAD Design (Fusion 360)
Modeled in **Autodesk Fusion 360** using the actual TR 20x2 thread profile as a virtual cutting tool:
1. Base blank created via **Revolve** (Ø 10 mm bore, concave outer throat with R 10.15 mm).
2. Temporary **TR 20x2** cylinder (*Modeled* thread, ISO Metric Trapezoidal Threads, class 7e) positioned horizontally at a center distance of 22.35 mm.
3. Duplicated with a **Circular Pattern (40x, Bodies)** around the gear axis and subtracted in a single **Combine → Cut** operation.

> The source files are included in `/cad/` so the bore diameter or tooth count can easily be adjusted.

## Repository Structure
* `/cad/` – Fusion 360 (`.f3d`) and/or `.step` source files
* `/stl/` – Print-ready mesh (`STL Binary`, high refinement)
* `/docs/` – Reference images and dimension sketches

## Print Settings (Bambu Lab P1S)
Since load is minimal, the priority is **dimensional accuracy and clean tooth flanks**:

* **Nozzle:** 0.4 mm (or 0.2 mm for sharper fine teeth)
* **Layer height:** 0.08 mm – 0.12 mm
* **Wall generator:** `Arachne` (critical for crisp tooth tips)
* **Wall loops:** 5–6
* **Infill:** 40% (Gyroid)
* **Elephant foot compensation:** 0.15 mm (keeps the Ø 10 mm bore and bottom teeth free from binding)
* **Outer wall speed:** 40–60 mm/s
* **Material:** PETG, ABS/ASA, Nylon, or PLA+. *(PETG or ABS/ASA is preferred in a workshop environment with oil and metal chips.)*

## Installation & Notes
* Clean off any minor stringing or burrs before test-fitting.
* A light coat of **PTFE or silicone grease** on the TR 20x2 leadscrew helps keep motion smooth and reduces wear.
* After mounting, verify there is no missed counting or backlash slip on the sensor when reversing feed direction.
