# Evidence reports

This directory contains the report screenshots currently committed for the IHP SG13G2 GCD implementation.

| File | Evidence |
|---|---|
| `lvs.png` | ORFS-native final LVS result: reference and extracted netlists match |
| `drc.png` | Antenna-only DRC run: no antenna violations reported |
| `ir_report.png` | Static VDD/VSS IR summary and cell-area/power summary |
| `density_report.png` | Layer-density report showing six minimum-density violations |
| `final_power_report.png` | Final-stage power estimate; this file was renamed because the uploaded screenshot is a power report, not a timing report |

## Interpretation and scope

- The LVS and antenna screenshots document **scoped passes**. The antenna-only pass is not a full DRC pass.
- Density DRC is **not clean**: Activ and Metal1 through Metal5 are below the report's 35% minimum.
- Static IR analysis completed; it is not a substitute for dynamic droop, EM or full power-integrity signoff.
- The final power screenshot is a power breakdown. It does not contain WNS, TNS or a timing-path summary.

The root [README](../README.md) presents the numerical results, links these images, and explains the limitations.

These are screenshots for quick review. Native raw ORFS reports and logs have not yet been committed. Preserve raw tool output unchanged when adding it; place interpretation in separate documentation rather than editing the reports themselves.
