# Evidence images

This directory contains screenshots captured from the IHP SG13G2 GCD implementation and analysis flow.

## Layout and implementation views

| File | Contents |
|---|---|
| `3d_view.png` | 3D layer-stack visualization of the layout |
| `final_placement.webp` | Placed standard-cell view |
| `final_clocks.webp` | Clock-related layout view |
| `global_routing.png` | Global-routing view |
| `final_routing.webp` | Routed-layout view |
| `final_layout.png` | Representative final layout view |
| `final_congestion.webp` | Congestion visualization |
| `final_worst_path.webp` | Critical-path overlay |
| `final_ir_drop.webp` | IR-drop visualization |

## Stage power reports

| File | Contents |
|---|---|
| `synthesis_power_report.png` | Synthesis-stage power estimate |
| `floorplan_power_report.png` | Floorplan-final power estimate |

The final-stage power estimate, LVS evidence, antenna-only DRC evidence, IR report and density report are stored in the top-level `reports/` directory.

These are evidence screenshots, not substitutes for the native raw reports, databases or signoff logs. The repository does not currently contain the exact RTL, SDC, config file, full tool logs or final GDS database.
