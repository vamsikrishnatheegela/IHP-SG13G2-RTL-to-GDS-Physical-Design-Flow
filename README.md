# IHP SG13G2 RTL-to-GDSII Physical Design Flow

<p align="center">
  <b>From RTL to a routed GDSII layout — documented step by step with OpenROAD-flow-scripts</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PDK-IHP%20SG13G2-blue" />
  <img src="https://img.shields.io/badge/Flow-OpenROAD%20Flow%20Scripts-informational" />
  <img src="https://img.shields.io/badge/Design-GCD-lightgrey" />
  <img src="https://img.shields.io/badge/Status-Experimental%20Physical%20Design-orange" />
</p>

> This repository records a hands-on RTL-to-GDSII implementation of a small GCD (greatest common divisor) design using the IHP SG13G2 process design kit and OpenROAD-flow-scripts. It is written as an engineering notebook: what was run, what was inspected, what passed, what did not pass, and what should be improved next.

---

## Contents

- [Project overview](#project-overview)
- [What this project demonstrates](#what-this-project-demonstrates)
- [Design and technology](#design-and-technology)
- [Toolchain](#toolchain)
- [Physical-design flow](#physical-design-flow)
- [Results at a glance](#results-at-a-glance)
- [Detailed verification results](#detailed-verification-results)
- [Timing analysis](#timing-analysis)
- [Static IR-drop analysis](#static-ir-drop-analysis)
- [DRC, density, and antenna checks](#drc-density-and-antenna-checks)
- [Layout inspection and screenshots](#layout-inspection-and-screenshots)
- [Reproducing the flow](#reproducing-the-flow)
- [Repository structure](#repository-structure)
- [What I learned](#what-i-learned)
- [Known limitations and next steps](#known-limitations-and-next-steps)
- [References](#references)

---

## Project overview

The goal was to take a synthesizable RTL design through a practical digital implementation flow and inspect the physical-design outputs rather than stopping at synthesis.

The GCD circuit is intentionally modest in complexity. That keeps the design manageable while exposing the important stages of a real implementation flow:

1. RTL elaboration and synthesis.
2. Floorplanning and power planning.
3. Placement and timing-driven optimization.
4. Clock-tree synthesis (CTS).
5. Global and detailed routing.
6. Parasitic extraction and timing analysis.
7. GDSII stream generation.
8. Layout inspection and physical verification.

The project uses the **IHP SG13G2 PDK** through the corresponding OpenROAD-flow-scripts platform.

### Project objectives

- Understand how RTL is transformed into standard-cell instances and routed geometry.
- Run an end-to-end OpenROAD-flow-scripts implementation for the IHP SG13G2 platform.
- Inspect the generated GDSII in KLayout.
- Run and interpret LVS, antenna, static IR, timing, and design-rule checks.
- Record actual results, including incomplete or failing checks, without presenting the run as a signoff tapeout.

### Scope note

This is a learning and flow-validation project. A generated GDSII file is not, by itself, proof of foundry signoff or tapeout readiness. The DRC and timing limitations listed below are part of the project record.

---

## What this project demonstrates

| Area | What is demonstrated |
|---|---|
| RTL implementation | GCD design used as the implementation target |
| Synthesis | RTL mapped to a standard-cell implementation |
| Floorplanning | Core and die planning through the platform flow |
| Placement | Standard-cell placement |
| CTS | Clock-tree synthesis stage completed |
| Routing | Global and detailed routing stages completed |
| Stream-out | Final GDSII generated |
| Layout viewing | GDSII opened and inspected in KLayout |
| LVS | ORFS-native LVS reported matching netlists |
| Antenna | IHP antenna-only check reported no violations |
| IR analysis | Static power-grid IR analysis completed |
| Timing | Timing reports generated; 1.5 ns target was not met |
| DRC | Density and minimum-rule checks remain failing |

---

## Design and technology

### Design under test: GCD

The implemented block computes the greatest common divisor of two input values. The exact RTL source and interface should be added under `rtl/` from the local project directory.

**RTL source:** `rtl/gcd.v` — to be added from the exact source used for the run.

> Do not substitute a newly written GCD module and describe it as the original implementation. The RTL used for a reproducible run should be copied from the actual local ORFS design directory.

### Process design kit

| Item | Value |
|---|---|
| PDK | IHP SG13G2 |
| Technology family | 130 nm BiCMOS process platform |
| OpenROAD platform name | `ihp-sg13g2` |
| Nominal supply used in IR configuration | 1.2 V |
| Ground net | VSS, 0.0 V |
| IR analysis layer configured | Metal1 |

The PDK is not redistributed in this repository. Obtain it from the official IHP Open PDK project and configure the local environment according to its documentation.

### Flow configuration

The ORFS design configuration used:

```text
flow/designs/ihp-sg13g2/gcd/config.mk
```

The local configuration file should be copied into `config/config.mk` if you want this repository to preserve the exact run setup. It is not included yet because the exact file contents were not available through this GitHub session.

---

## Toolchain

The following tool versions were recorded in the working Ubuntu environment during the project.

| Tool | Recorded version / build |
|---|---|
| Ubuntu | 22.04.5 LTS |
| OpenROAD | build `edf00dff99f6c40d67a30c0e22a8191c5d2ed9d6` |
| OpenROAD-flow-scripts | Docker flow using `openroad/orfs:latest` |
| Yosys | 0.46 |
| Verilator | 5.036 |
| Icarus Verilog | 11.0 |
| OpenSTA | 2.6.0 |
| KLayout | 0.30.7 desktop executable |
| Magic | 8.3.679 |
| Netgen | 1.5.278 |

The Python KLayout module was separately reported as version 0.29.12. That differs from the desktop executable version and should be kept in mind when reproducing scripts that import the Python module.

### Important reproducibility note

The Docker image was referenced as `openroad/orfs:latest`. The `latest` tag is mutable, so a future run may pull a different image. For strict reproducibility, record the image digest and pin the image rather than relying on the tag.

---

## Physical-design flow

The flow was executed through the OpenROAD-flow-scripts IHP SG13G2 GCD design configuration.

### 1. RTL and synthesis

The RTL is elaborated and synthesized into a standard-cell netlist using the platform's synthesis setup and technology libraries.

**What to inspect:**
- Synthesis log and warnings.
- Mapped netlist.
- Cell statistics.
- Synthesis timing estimates.

**Screenshot slot — synthesis results**

![Synthesis statistics](docs/images/synthesis-statistics.png)

_Add a screenshot of the synthesis summary or cell statistics at the path shown above._

### 2. Floorplanning and power planning

The flow establishes the die/core region and prepares the physical environment for cell placement and routing. Power planning creates the power-distribution structure using the platform configuration.

**What to inspect:**
- Die and core dimensions.
- Core utilization.
- Row and site setup.
- Power-grid connectivity and geometry.

**Screenshot slot — floorplan**

![Floorplan view](docs/images/floorplan.png)

_Add a screenshot of the floorplan showing the core, rows, and power structures._

### 3. Placement

Standard cells are placed within the floorplan. Placement optimization attempts to improve timing and legality while respecting physical constraints.

**What to inspect:**
- Placed standard-cell distribution.
- Congestion indicators.
- Placement density.
- Timing before and after optimization.

**Screenshot slot — placement**

![Placement view](docs/images/placement.png)

_Add a screenshot of the placed design._

### 4. Clock-tree synthesis

CTS builds the clock distribution network. It inserts and sizes clock buffers/inverters to distribute the clock to sequential elements while managing skew and transition constraints.

**What to inspect:**
- Clock-tree topology.
- Number and type of inserted clock cells.
- Clock latency and skew.
- Setup and hold timing after CTS.

**Screenshot slot — clock tree**

![Clock tree](docs/images/clock-tree.png)

_Add a screenshot of the clock tree or CTS report._

### 5. Routing

The design proceeds through global routing and detailed routing. Detailed routing creates legal physical interconnect on the available routing layers and checks routing constraints.

**What to inspect:**
- Global-route congestion.
- Detailed-route completion.
- DRC markers from routing.
- Signal and clock routing.

**Screenshot slot — routed layout**

![Routed layout](docs/images/routed-layout.png)

_Add a KLayout or OpenROAD screenshot showing the routed design._

### 6. Parasitic extraction and timing

Parasitic extraction estimates interconnect resistance and capacitance. The extracted parasitics are used for more realistic timing analysis than ideal-wire estimates.

The final run produced timing reports, but the configured 1.5 ns clock target was not achieved. See [Timing analysis](#timing-analysis).

**Screenshot slot — critical path**

![Critical path timing](docs/images/critical-path.png)

_Add a screenshot of the worst setup path report. Include startpoint, endpoint, path delay, required time, slack, and the relevant cell/net delay breakdown. Avoid cropping out units or report context._

### 7. GDSII generation

The final stream-out stage generated the GDSII layout.

Recorded output path:

```text
flow/results/ihp-sg13g2/gcd/base/6_final.gds
```

Other final implementation database and exchange outputs were also generated, including ODB, Verilog, SPEF, and DEF files.

**Screenshot slot — 2D GDSII**

![GDSII 2D view](docs/images/gds-2d.png)

_Add a screenshot of the final GDSII in KLayout._

**Screenshot slot — 3D / 2.5D view**

![GDSII 3D view](docs/images/gds-3d.png)

_Add a 3D or 2.5D layer-stack visualization. Include the viewer name and the method used to generate the view._

---

## Results at a glance

The table below reflects the results recorded during the project audit. “Completed” means the analysis or implementation stage ran; it does not automatically mean the design passed every acceptance criterion.

| Stage / check | Recorded status | Notes |
|---|---|---|
| RTL synthesis | **PASS** | Synthesis completed |
| Floorplanning | **COMPLETED** | Flow stage completed |
| Placement | **COMPLETED** | Flow stage completed |
| CTS | **COMPLETED** | Flow stage completed |
| Routing | **COMPLETED** | Flow stage completed |
| GDS generation | **PASS** | Final GDSII generated |
| KLayout inspection | **PASS** | GDSII opened and visually inspected |
| ORFS-native LVS | **PASS** | Netlists reported as matching |
| Antenna-only DRC | **PASS** | No antenna violations reported by the antenna-only run |
| Static IR analysis | **COMPLETED** | Numerical results recorded below |
| Density DRC | **FAIL** | Six density rules failed |
| Minimum DRC | **FAIL** | Minimum-rule deck reported violations |
| Timing at 1.5 ns target | **FAIL** | Negative WNS and TNS |

### Verification status legend

- **PASS** — the reported check completed and met the check's stated criteria.
- **FAIL** — the report identified a violation or unmet target.
- **COMPLETED** — the stage or analysis ran, but this label alone does not claim signoff.
- **NOT INCLUDED** — evidence or source files have not yet been committed to this repository.

---

## Detailed verification results

### LVS — PASS

The authoritative LVS result for the GCD run came from the ORFS-native final LVS stage.

Log:

```text
logs/ihp-sg13g2/gcd/base/6_lvs.log
```

The log reported:

```text
INFO : Congratulations! Netlists match.
```

This is the result recorded for the GCD design. An earlier separate custom KLayout LVS attempt did not match; that experimental route was not used as the final pass result.

**Screenshot slot — LVS result**

![LVS pass](docs/images/lvs-pass.png)

_Add a screenshot showing the ORFS-native LVS log result and the matching top-level design._

### Antenna check — PASS

An antenna-only DRC run was performed using the IHP SG13G2 KLayout DRC script against the original final GDSII.

Command used:

```bash
PDK="$HOME/VLSI/PDKs/ihp_sg13g2/ihp-sg13g2"
GDS="$HOME/VLSI/OpenROAD-flow-scripts/flow/results/ihp-sg13g2/gcd/base/6_final.gds"

python3 "$PDK/libs.tech/klayout/tech/drc/run_drc.py" \
  --path="$GDS" \
  --antenna_only \
  --run_dir="$HOME/VLSI/DRC_Audit/ANTENNA_ONLY"
```

Recorded result:

```text
KLayout DRC Check Passed: No DRC violations detected in the layout.
```

The reported antenna-only check took approximately 6.96 seconds.

**Scope:** this pass is specific to the antenna-only run. It must not be interpreted as a pass of the complete minimum-spacing, enclosure, density, or full signoff DRC deck.

**Screenshot slot — antenna check**

![Antenna DRC pass](docs/images/antenna-pass.png)

_Add a screenshot of the antenna-only DRC summary._

### Static IR-drop analysis — COMPLETED

The ORFS IHP configuration used the following supply setup:

```make
PWR_NETS_VOLTAGES ?= VDD 1.2
GND_NETS_VOLTAGES ?= VSS 0.0
IR_DROP_LAYER ?= Metal1
```

The recorded values from the report were:

| Metric | VDD | VSS |
|---|---:|---:|
| Worst-case voltage | 1.19 V | 0.00650 V |
| Average voltage | 1.20 V | 0.000617 V |
| Average IR drop | 0.000569 V | 0.000617 V |
| Worst-case IR drop | 0.00918 V | 0.00650 V |
| Percentage drop | 0.77% | 0.54% |

For VDD, the worst-case drop was approximately **9.18 mV** relative to the configured 1.2 V supply. The VSS result is reported as the tool presented it; do not read the listed VSS node voltage as a direct equivalent of the VDD supply-drop metric.

Report location:

```text
logs/ihp-sg13g2/gcd/base/6_report.log
```

**Interpretation:** static IR analysis ran and generated numerical results. This repository does not claim dynamic droop, package-level analysis, EM signoff, or foundry power-integrity signoff.

**Screenshot slot — IR-drop visualization/report**

![IR drop](docs/images/ir-drop.png)

_Add the power-grid voltage/IR heatmap and the corresponding report summary._

---

## Timing analysis

The timing target used for the audited comparison was **1.5 ns**.

The earlier reported result was:

| Metric | Earlier recorded value |
|---|---:|
| WNS | -0.17 ns |
| TNS | -4.79 ns |
| Minimum period | 1.67 ns |
| Maximum frequency estimate | 600.09 MHz |

A later timing experiment, referred to in the local work as `timing_try`, reported:

| Metric | Latest recorded value |
|---|---:|
| WNS | -0.19 ns |
| TNS | -3.78 ns |
| Minimum period | 1.68 ns |
| Maximum frequency estimate | 594.48 MHz |

The latest result still misses the 1.5 ns target. The approximate maximum frequency is derived from the reported minimum period:

[
f_{max} approx rac{1}{T_{min}}
]

For a 1.68 ns minimum period:

[
f_{max} approx rac{1}{1.68	ext{ ns}} approx 595.2	ext{ MHz}
]

The flow's reported 594.48 MHz is consistent with rounding and the tool's detailed calculation.

### What negative slack means

- **WNS (Worst Negative Slack):** the most timing-critical setup path's slack. A negative value means at least one path violates the required timing.
- **TNS (Total Negative Slack):** the sum of negative slack across violating endpoints/paths as defined by the timing tool's report.
- **Minimum period:** the minimum clock period estimated from the analyzed timing paths.
- **Fmax:** the reciprocal of the minimum period, subject to the assumptions and constraints of that analysis.

A positive timing result is not established here. The project therefore records timing as **FAIL at the 1.5 ns target**.

**Screenshot slot — timing summary**

![Timing summary](docs/images/timing-summary.png)

_Add the timing summary showing WNS, TNS, minimum period, and target period._

**Screenshot slot — critical path detail**

![Critical path detail](docs/images/critical-path.png)

_Add the expanded worst path report, ideally including the path schematic if available._

---

## DRC, density, and antenna checks

Physical verification is not one single pass/fail switch. Different checks evaluate different classes of layout rules. This project keeps those results separate.

### Density DRC — FAIL

The original GCD GDSII failed six global density rules in the recorded density run:

| Rule | Reported density | Minimum | Shortfall |
|---|---:|---:|---:|
| AFil.g | 27.362% | 35% | 7.638 percentage points |
| M1.j | 29.794% | 35% | 5.206 percentage points |
| M2.j | Violated | 35% | See detailed report |
| M3.j | Violated | 35% | See detailed report |
| M4.j | Violated | 35% | See detailed report |
| M5.j | 26.15% | 35% | 8.85 percentage points |

The exact reported Metal5 area was 10,459.08 µm², corresponding to 26.15% density against a 35% minimum.

Top-metal density measurements recorded during the audit were:
- TopMetal1: 33.74%, within its reported 25%–70% range.
- TopMetal2: 33.34%, within its reported 25%–70% range.

### Minimum-rule DRC — FAIL

A minimum-rule DRC run on the experimental filled GDS reported numerous violations, including rule families such as:
- Metal width and spacing.
- Via geometry.
- Metal enclosure.
- Active and gate geometry.
- Filler-related rules.
- Seal-ring-related interactions.

The experimental filled layout produced a very large violation count (8,970 in the recorded maximum DRC run). It was not accepted as a clean layout.

### Experimental filler and seal-ring work

Seal-ring and filler experiments were performed as a separate branch of investigation. The generated files were:

```text
~/VLSI/DRC_Audit/GCD_FINISH/gcd_sealed.gds
~/VLSI/DRC_Audit/GCD_FINISH/gcd_filled.gds
```

These experiments did **not** resolve the density violations. Density-only DRC continued to fail the same six density rules. The more extensive DRC on the filled GDS introduced or exposed many additional violations.

For that reason:
- The original ORFS output `6_final.gds` remains the baseline GDS.
- The experimental filled/sealed GDS files are not presented as final or signoff-clean outputs.
- The filler/seal-ring experiment is recorded as an unsuccessful attempt, not as a completed tapeout step.

**Screenshot slot — density DRC**

![Density DRC](docs/images/density-drc.png)

_Add the KLayout density report or the relevant violation summary._

**Screenshot slot — minimum DRC**

![Minimum DRC](docs/images/minimum-drc.png)

_Add the minimum-rule DRC summary and, optionally, representative violation markers._

**Screenshot slot — filler experiment**

![Filler experiment](docs/images/filler-experiment.png)

_Add side-by-side views of the original and experimental layouts, with a note that the experimental version did not pass the complete checks._

---

## Layout inspection and screenshots

The final GDSII was opened successfully in KLayout and visually inspected. The repository reserves image paths so the documentation can become a visual project walkthrough as screenshots are added.

| Screenshot | Suggested file | What to capture |
|---|---|---|
| Floorplan | `docs/images/floorplan.png` | Core, die, rows, power structures |
| Placement | `docs/images/placement.png` | Standard-cell placement |
| Clock tree | `docs/images/clock-tree.png` | CTS topology or clock buffers |
| Global routing | `docs/images/global-routing.png` | Global routing/congestion |
| Detailed routing | `docs/images/routed-layout.png` | Routed signal geometry |
| 2D GDS | `docs/images/gds-2d.png` | Full-chip GDS view |
| 3D / 2.5D GDS | `docs/images/gds-3d.png` | Layer stack visualization |
| Critical path | `docs/images/critical-path.png` | Expanded worst path |
| Timing summary | `docs/images/timing-summary.png` | WNS, TNS, period, Fmax |
| LVS | `docs/images/lvs-pass.png` | Netlist match result |
| Antenna | `docs/images/antenna-pass.png` | Antenna-only pass |
| IR drop | `docs/images/ir-drop.png` | Voltage map and numerical report |
| Density DRC | `docs/images/density-drc.png` | Density violation report |
| Minimum DRC | `docs/images/minimum-drc.png` | Minimum-rule violations |

To add a screenshot, save it using the matching filename under `docs/images/`. The Markdown image links above will then render automatically.

> Tip: Capture screenshots directly from the tool where possible. Keep enough of the window visible to identify the application, design name, layer visibility, units, and report heading. For critical paths and DRC reports, include the relevant numbers rather than only a colored visualization.

---

## Reproducing the flow

These commands assume:
- Ubuntu or a compatible Linux host.
- OpenROAD-flow-scripts cloned locally.
- The IHP SG13G2 PDK installed and configured.
- Docker installed and accessible to the current user.
- The ORFS IHP SG13G2 platform and GCD design available in the checked-out flow tree.

### 1. Clone OpenROAD-flow-scripts

```bash
git clone https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts.git
cd OpenROAD-flow-scripts/flow
```

For a reproducible project, use the same ORFS revision as the original run rather than an arbitrary future checkout. The exact original ORFS commit should be recorded in `docs/run-manifest.md` when recovered from the local machine.

### 2. Run the IHP SG13G2 GCD design

```bash
cd ~/VLSI/OpenROAD-flow-scripts/flow
./util/docker_shell -- make DESIGN_CONFIG=designs/ihp-sg13g2/gcd/config.mk
```

### 3. Locate the final outputs

```bash
find results/ihp-sg13g2/gcd/base -maxdepth 1 -type f -printf '%f\n' | sort
```

Known final artifacts include:

```text
6_final.gds
6_final.odb
6_final.v
6_final.spef
6_final.def
gcd_reference.cdl
```

### 4. Open the GDSII in KLayout

```bash
klayout results/ihp-sg13g2/gcd/base/6_final.gds
```

### 5. Run antenna-only DRC

```bash
PDK="$HOME/VLSI/PDKs/ihp_sg13g2/ihp-sg13g2"
GDS="$HOME/VLSI/OpenROAD-flow-scripts/flow/results/ihp-sg13g2/gcd/base/6_final.gds"

python3 "$PDK/libs.tech/klayout/tech/drc/run_drc.py" \
  --path="$GDS" \
  --antenna_only \
  --run_dir="$HOME/VLSI/DRC_Audit/ANTENNA_ONLY"
```

### 6. Inspect the reports and logs

```bash
cd ~/VLSI/OpenROAD-flow-scripts/flow
ls reports/ihp-sg13g2/gcd/base
ls logs/ihp-sg13g2/gcd/base
```

Useful report/log files recorded during this run include:
- `6_lvs.log` — final LVS.
- `6_report.log` — final report including static IR summary.
- Timing reports under `reports/ihp-sg13g2/gcd/base`.

The precise filenames produced by ORFS can vary with the flow revision and configuration. Inspect the local report directory rather than assuming every report name is identical.

---

## Repository structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── rtl/
│   └── README.md
├── constraints/
│   └── README.md
├── config/
│   └── README.md
├── reports/
│   ├── timing/
│   ├── ir-drop/
│   ├── drc/
│   └── README.md
├── verification/
│   ├── lvs/
│   ├── antenna/
│   └── README.md
├── layout/
│   └── README.md
└── docs/
    ├── run-manifest.md
    ├── flow-overview.md
    ├── results-and-limitations.md
    └── images/
        └── README.md
```

Some folders initially contain only a README or placeholder note. Add the original run files and screenshots from the local machine to complete the archive.

---

## What I learned

This project made one thing particularly clear: **getting a GDSII file is a milestone, not the finish line.**

The flow can complete synthesis, placement, CTS, routing, and stream-out while some physical verification criteria still fail. The most useful part of the audit was separating checks that passed from checks that merely ran.

A few practical takeaways:

1. **A successful route does not guarantee clean signoff DRC.** Density, minimum geometry, antenna, and other rule classes need to be checked independently.
2. **LVS and DRC answer different questions.** LVS checks whether the extracted layout connectivity matches the reference netlist; DRC checks geometric and process-rule compliance.
3. **Antenna-only DRC is not full DRC.** A pass in one rule category must not be generalized to all physical rules.
4. **Static IR results need context.** Supply definitions, power-grid assumptions, analysis layer, and workload assumptions all matter.
5. **Timing closure is constraint-dependent.** A completed implementation can still miss the target clock period.
6. **Experimental layout edits need a complete re-check.** Adding filler or a seal ring can affect many rule categories; it is not safe to assume that a visually fuller layout is a cleaner layout.

---

## Known limitations and next steps

The current project record is intentionally transparent about its open items.

### Not yet committed

The connected GitHub session did not have access to the files on the original Ubuntu workstation. These source and binary artifacts still need to be copied into this repository from the local machine:

- Exact GCD RTL source.
- Exact `config.mk` and SDC used for the run.
- Relevant synthesis, placement, CTS, routing, timing, and DRC reports.
- Original final GDSII and, optionally, DEF/ODB/SPEF outputs.
- Actual screenshots for the image slots in this README.
- ORFS commit hash and Docker image digest for complete run provenance.

### Engineering follow-up

- Review the six density violations and determine whether the floorplan, utilization, power grid, or density-fill methodology should be changed.
- Re-run the complete DRC deck after any physical modification.
- Investigate the critical timing path and identify whether cell delay, fanout, or interconnect delay dominates.
- Re-run timing at the intended target after changes.
- Preserve a clean separation between the original baseline GDS and any experimental GDS.
- Record tool versions, PDK release, ORFS revision, configuration, and command lines in a run manifest.

### Signoff disclaimer

This repository documents an educational implementation and verification exercise. It does not claim foundry signoff, manufacturability approval, silicon validation, or completed tapeout.

---

## References

- [IHP Open Source PDK](https://github.com/IHP-GmbH/IHP-Open-PDK)
- [OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts)
- [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD)
- [KLayout](https://www.klayout.de/)
- [Yosys](https://github.com/YosysHQ/yosys)
- [OpenSTA](https://github.com/The-OpenROAD-Project/OpenSTA)

---

## About

Created by **Vamsi Krishna Theegela** as a practical physical-design learning project.

The aim of this repository is not to make every result look perfect. It is to make the implementation process understandable, reproducible, and technically honest — including the parts that still need work.

If you find an issue in the documentation or have suggestions for improving the flow, feel free to open an issue or start a discussion.
