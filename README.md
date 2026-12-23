# IHP SG13G2 GCD: RTL-to-GDSII Physical Design

<p align="center">
  <strong>An end-to-end digital physical-design exercise using OpenROAD-flow-scripts and the IHP SG13G2 PDK.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PDK-IHP%20SG13G2-blue" alt="IHP SG13G2">
  <img src="https://img.shields.io/badge/Flow-OpenROAD--flow--scripts-informational" alt="OpenROAD flow scripts">
  <img src="https://img.shields.io/badge/Design-GCD-lightgrey" alt="GCD design">
  <img src="https://img.shields.io/badge/Verification-LVS%20%2B%20Antenna%20pass-success" alt="LVS and antenna pass">
  <img src="https://img.shields.io/badge/Signoff-not%20complete-orange" alt="Signoff not complete">
</p>

<p align="center">
  <img src="docs/images/3d_view.png" alt="3D visualization of the routed GCD layout" width="82%">
</p>

<p align="center"><em>3D visualization of the final GCD layout. This is a layer-stack visualization of layout geometry, not a transistor-level 3D device simulation.</em></p>

---

## Project at a glance

This repository documents a practical RTL-to-GDSII implementation of a small **greatest common divisor (GCD)** design on the **IHP SG13G2** process platform using **OpenROAD-flow-scripts (ORFS)**. The target is the ORFS IHP SG13G2 GCD design; the focus of this project is understanding and auditing the physical-design flow rather than proposing a new GCD architecture.

The flow was taken through synthesis, floorplanning, placement, clock-tree synthesis, global routing, detailed routing, parasitic extraction and GDSII generation. The resulting layout was inspected and selected physical-verification and analysis steps were run.

The repository deliberately records both successful checks and open issues. **A generated GDSII is not equivalent to a signoff-clean layout.**

| Item | Recorded setup |
|---|---|
| Design | GCD |
| PDK / platform | IHP SG13G2 / `ihp-sg13g2` |
| Process family | 130 nm SiGe BiCMOS platform |
| Physical-design flow | OpenROAD-flow-scripts |
| Host OS | Ubuntu 22.04.5 LTS |
| Flow execution | Docker, `openroad/orfs:latest` |
| Nominal supply used for IR analysis | 1.2 V |
| Clock target used in the timing audit | 1.5 ns |
| Final stream-out | `6_final.gds` |

## Key outcomes

| Check / stage | Result | Engineering interpretation |
|---|---|---|
| Synthesis | **Completed** | Mapped implementation and reports generated |
| Floorplan / power planning | **Completed** | Physical floorplan stages executed |
| Placement | **Completed** | Standard-cell placement generated |
| Clock-tree synthesis | **Completed** | Clock distribution stage executed |
| Global and detailed routing | **Completed** | Routed layout generated |
| GDSII stream-out | **PASS** | Final GDSII file generated |
| ORFS-native LVS | **PASS** | Reference and extracted netlists matched |
| Antenna-only DRC | **PASS** | Antenna-only run reported no violations |
| Static IR-drop analysis | **Completed** | Numerical VDD/VSS results reported |
| Timing at 1.5 ns | **NOT MET** | Latest audited WNS/TNS are negative |
| Density DRC | **FAIL** | Six reported density minimums are below their limits |
| Minimum-rule DRC on experimental filled GDS | **FAIL** | Experimental run reported 8,970 errors |

**Overall status:** the digital implementation flow reaches GDSII and the recorded LVS and antenna-only checks pass. Timing closure and density-rule compliance remain open. This is a learning/flow-validation result, not a foundry signoff or tapeout result.

---

## Physical-design flow

The implementation follows the conventional digital backend sequence:

1. **RTL elaboration and synthesis** – convert the RTL into a technology-mapped standard-cell netlist.
2. **Floorplanning** – define the die/core area, rows, sites and physical planning context.
3. **Power planning** – construct the power-distribution network using the platform setup.
4. **Placement and optimization** – place standard cells and optimize timing/physical legality.
5. **Clock-tree synthesis (CTS)** – build the clock distribution network.
6. **Global routing** – estimate routing resources and congestion.
7. **Detailed routing** – create detailed interconnect geometry.
8. **Extraction and timing analysis** – generate parasitic-aware timing data and reports.
9. **GDSII stream-out** – generate the final layout database.
10. **Physical verification and analysis** – inspect the layout and run LVS, antenna, density, timing and static IR checks.

### Implementation views

The images below are actual project screenshots uploaded from the flow. They are included as evidence of the implementation stages, not as synthetic illustrations.

#### Placement and clock distribution

<p align="center">
  <img src="docs/images/final_placement.webp" alt="Placed standard-cell layout" width="49%">
  <img src="docs/images/final_clocks.webp" alt="Clock distribution and clock-related layout view" width="49%">
</p>

- **Placement:** standard-cell placement view.
- **Clock view:** clock-related layout view after the CTS stage.

#### Routing and final layout

<p align="center">
  <img src="docs/images/global_routing.png" alt="Global routing view" width="49%">
  <img src="docs/images/final_routing.webp" alt="Detailed routed layout" width="49%">
</p>

<p align="center">
  <img src="docs/images/final_layout.png" alt="Final routed GDS layout" width="82%">
</p>

The routing screenshots show the design at different stages/views. The final layout image is retained as the representative full-layout view; an identical duplicate upload was removed.

#### Congestion, critical path and IR map

<p align="center">
  <img src="docs/images/final_congestion.webp" alt="Routing congestion map" width="49%">
  <img src="docs/images/final_worst_path.webp" alt="Critical path overlay" width="49%">
</p>

<p align="center">
  <img src="docs/images/final_ir_drop.webp" alt="Static IR-drop visualization" width="82%">
</p>

These views are useful for discussing physical effects that are not visible from RTL alone: routing-resource pressure, the physical path taken by a timing-critical connection, and spatial variation in the power-grid analysis.

#### 3D layout view

<p align="center">
  <img src="docs/images/3d_view.png" alt="3D view of the GDS layout" width="82%">
</p>

The 3D view is a visualization of the layout layers in a vertical stack. The accuracy of the vertical geometry depends on the layer mapping and thickness definitions supplied to the viewer; it should not be interpreted as a 3D device simulation or process cross-section validation.

---

## Timing analysis

The audited timing target was **1.5 ns**. The latest recorded timing experiment (`timing_try`) reported:

| Metric | Latest recorded result |
|---|---:|
| Target clock period | 1.50 ns |
| Worst negative slack (WNS) | **-0.19 ns** |
| Total negative slack (TNS) | **-3.78 ns** |
| Minimum period | **1.68 ns** |
| Reported maximum frequency | **594.48 MHz** |

The minimum period is above the 1.5 ns target, and WNS/TNS are negative. Therefore, the design **does not meet the 1.5 ns timing target**.

The critical-path image above is a physical path visualization. The uploaded file named `reports/timing_report.png` was inspected and found to contain a power report rather than timing data; it has been renamed to `reports/final_power_report.png`. The timing values in this section are the latest values recorded during the project audit, not values extracted from that power screenshot.

### What the timing result means

- **WNS** identifies the worst setup slack; a negative value indicates a setup violation.
- **TNS** accumulates negative slack across violating endpoints as defined by the timing report.
- **Minimum period** is the minimum clock period estimated by the timing analysis.
- **Fmax** is the reported reciprocal-period frequency estimate for that analysis.

The next timing-closure step is to inspect the worst path's cell and net delay contributions, then evaluate optimization changes and re-run timing. No timing-closure claim is made here.

---

## Static IR-drop analysis

Static IR analysis completed with the following ORFS supply configuration:

~~~make
PWR_NETS_VOLTAGES ?= VDD 1.2
GND_NETS_VOLTAGES ?= VSS 0.0
IR_DROP_LAYER ?= Metal1
~~~

The final report screenshot is available at [reports/ir_report.png](reports/ir_report.png).

| Report metric | VDD | VSS |
|---|---:|---:|
| Configured supply | 1.20 V | 0.00 V |
| Worst-case voltage | 1.19 V | 0.00650 V |
| Average voltage | 1.20 V | 0.000617 V |
| Average IR drop | 0.000569 V | 0.000617 V |
| Worst-case IR drop | 0.00918 V | 0.00650 V |
| Percentage drop | 0.77% | 0.54% |

For VDD, the reported worst-case drop is **9.18 mV (0.77%)** relative to the configured 1.2 V supply. The VSS values are reproduced as reported by the tool; interpret them in the context of the report's ground-net convention rather than as a second positive supply rail.

This is a **completed static IR analysis**, not a claim of dynamic voltage-droop, package-level, electromigration or full power-integrity signoff.

---

## Power estimates

The uploaded power screenshots show stage-level reports from synthesis, floorplan-final and final implementation. Their reported total power values are:

| Flow stage | Reported total power |
|---|---:|
| Synthesis | 1.97 mW |
| Floorplan final | 2.01 mW |
| Final implementation | 2.98 mW |

The stage reports are available here:

- [Synthesis-stage power report](docs/images/synthesis_power_report.png)
- [Floorplan-final power report](docs/images/floorplan_power_report.png)
- [Final power report](reports/final_power_report.png)

The reports show the estimated internal, switching and leakage components, with the final report also including a clock-power contribution. These values are tool estimates under the run's constraints and activity assumptions; they are not measured silicon power or signoff power numbers. They should not be compared across stages as though they were independent measurement runs under a fully specified workload.

---

## Physical verification

### LVS — PASS

The authoritative final LVS result is from the ORFS-native final LVS stage:

~~~text
INFO : Congratulations! Netlists match.
~~~

The uploaded evidence is [reports/lvs.png](reports/lvs.png). This confirms that the compared reference and extracted layout netlists matched for this run. An earlier separate custom KLayout LVS attempt was not the authoritative result; the ORFS-native final LVS log is the reported pass.

### Antenna-only DRC — PASS

The uploaded [reports/drc.png](reports/drc.png) screenshot shows the antenna-check completion message:

~~~text
KLayout DRC Check Passed: No DRC violations detected in the layout.
~~~

**Scope matters:** this screenshot is from the antenna-only run. It does not mean the complete IHP minimum-geometry and density DRC deck passed.

The antenna-only run was executed using the IHP SG13G2 KLayout DRC script:

~~~bash
PDK="$HOME/VLSI/PDKs/ihp_sg13g2/ihp-sg13g2"
GDS="$HOME/VLSI/OpenROAD-flow-scripts/flow/results/ihp-sg13g2/gcd/base/6_final.gds"

python3 "$PDK/libs.tech/klayout/tech/drc/run_drc.py" \
  --path="$GDS" \
  --antenna_only \
  --run_dir="$HOME/VLSI/DRC_Audit/ANTENNA_ONLY"
~~~

### Density DRC — FAIL

The uploaded [density report](reports/density_report.png) records the following layer densities:

| Layer / report entry | Measured density | Allowed range / minimum | Result |
|---|---:|---:|---|
| Activ | 27.36% | Min. 35% | **FAIL** |
| Metal1 | 29.79% | Min. 35% | **FAIL** |
| Metal2 | 22.42% | Min. 35% | **FAIL** |
| Metal3 | 22.73% | Min. 35% | **FAIL** |
| Metal4 | 22.97% | Min. 35% | **FAIL** |
| Metal5 | 25.72% | Min. 35% | **FAIL** |
| TopMetal1 | 33.40% | 25%–70% | PASS |
| TopMetal2 | 33.48% | 25%–70% | PASS |

The report therefore records six density minimum violations (Activ and Metal1 through Metal5). The two top-metal entries shown are within their reported density ranges. These results are why the baseline GDS is not described as DRC-clean.

### Minimum-rule and filler/seal-ring experiment

A separate experiment added filler and seal-ring geometry to copies of the layout:

~~~text
gcd_sealed.gds
gcd_filled.gds
~~~

The experiment did not resolve the density failures. The maximum DRC run on the experimental filled GDS reported **8,970 errors**. The experiment was not accepted as a clean result, and the original ORFS output `6_final.gds` remains the baseline. The experimental files are not represented as signoff outputs.

---

## Reproducing the implementation

The commands below describe the original local flow setup. They assume that the IHP SG13G2 PDK, ORFS checkout, Docker and the required platform files are already installed.

### Run the ORFS GCD design

~~~bash
cd ~/VLSI/OpenROAD-flow-scripts/flow

./util/docker_shell -- make \
  DESIGN_CONFIG=designs/ihp-sg13g2/gcd/config.mk
~~~

### Locate the generated results

~~~bash
cd ~/VLSI/OpenROAD-flow-scripts/flow

ls results/ihp-sg13g2/gcd/base/
ls reports/ihp-sg13g2/gcd/base/
ls logs/ihp-sg13g2/gcd/base/
~~~

Key outputs recorded locally include:

| Artifact | Purpose |
|---|---|
| `6_final.gds` | Streamed-out layout |
| `6_final.odb` | Final OpenDB implementation database |
| `6_final.def` | Final DEF |
| `6_final.v` | Final implementation netlist |
| `6_final.spef` | Extracted parasitics |
| `gcd_reference.cdl` | LVS reference CDL |

### Open the final GDS in KLayout

~~~bash
klayout ~/VLSI/OpenROAD-flow-scripts/flow/results/ihp-sg13g2/gcd/base/6_final.gds
~~~

For a repeatable run, pin the ORFS Git revision, Docker image digest and PDK revision. The original run used the mutable `openroad/orfs:latest` tag; a future pull of that tag may not reproduce the same tool environment.

---

## Repository contents and reproducibility status

~~~text
.
├── README.md
├── LICENSE
├── config/
├── constraints/
├── docs/
│   ├── flow-overview.md
│   ├── results-and-limitations.md
│   ├── run-manifest.md
│   └── images/
│       ├── 3d_view.png
│       ├── final_placement.webp
│       ├── final_clocks.webp
│       ├── global_routing.png
│       ├── final_routing.webp
│       ├── final_layout.png
│       ├── final_congestion.webp
│       ├── final_worst_path.webp
│       ├── final_ir_drop.webp
│       ├── synthesis_power_report.png
│       └── floorplan_power_report.png
├── reports/
│   ├── final_power_report.png
│   ├── ir_report.png
│   ├── lvs.png
│   ├── drc.png
│   └── density_report.png
├── rtl/
├── layout/
└── verification/
~~~

### Important files not yet committed

The GitHub repository currently contains the documentation and uploaded visual evidence, but the following original run artifacts are not present in the repository tree:

- Exact GCD RTL source used by the flow.
- Exact SDC and design configuration file.
- Raw ORFS reports and logs (including the full LVS, timing, IR and DRC logs).
- Final GDSII, ODB, DEF, Verilog and SPEF output files.
- Exact ORFS commit, PDK revision and Docker image digest.

Consequently, the README documents the recorded local run, but a clean checkout of this repository alone is **not yet a fully self-contained reproduction package**. The PDK itself is not redistributed here.

---

## Engineering takeaways

1. **GDS generation is not signoff.** A flow can finish routing and stream-out while timing and density checks still fail.
2. **LVS and DRC answer different questions.** LVS compares connectivity; DRC checks layout geometry against process rules.
3. **An antenna-only pass is a scoped result.** It cannot be generalized to complete DRC.
4. **Timing must be evaluated against the actual constraint.** This run generated a routed result but missed its 1.5 ns target.
5. **IR numbers need configuration context.** Supply values, analyzed layer and analysis type matter when interpreting the report.
6. **Physical modifications require re-verification.** The filler/seal-ring experiment illustrates why a layout change must be followed by a complete check sequence.

### Next engineering steps

- Add the exact RTL, SDC and ORFS design configuration used for the run.
- Pin and record the ORFS, PDK and Docker revisions.
- Investigate the six density violations and implement a process-appropriate density-fill strategy.
- Re-run the required minimum and full DRC checks after any geometry change.
- Analyze the critical timing path and pursue timing closure against the 1.5 ns target.
- Re-run LVS, antenna, DRC, timing and IR analysis on the final modified GDS.

---

## Tools and references

| Tool | Recorded version |
|---|---|
| Ubuntu | 22.04.5 LTS |
| Yosys | 0.46 |
| Verilator | 5.036 |
| Icarus Verilog | 11.0 |
| OpenSTA | 2.6.0 |
| KLayout desktop | 0.30.7 |
| Magic | 8.3.679 |
| Netgen | 1.5.278 |
| OpenROAD | build `edf00dff99f6c40d67a30c0e22a8191c5d2ed9d6` |

- [IHP Open Source PDK](https://github.com/IHP-GmbH/IHP-Open-PDK)
- [OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts)
- [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD)
- [KLayout](https://www.klayout.de/)
- [Yosys](https://github.com/YosysHQ/yosys)
- [OpenSTA](https://github.com/The-OpenROAD-Project/OpenSTA)

---

## About

Created by **Vamsi Krishna Theegela** as a hands-on digital physical-design and verification project.

The goal of this repository is to show the engineering process clearly: the implementation stages, the evidence produced, the checks that passed, and the work still required before signoff.
