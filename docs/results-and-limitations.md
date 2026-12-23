# Results and limitations

## Recorded outcomes

- ORFS-native LVS: PASS — netlists match.
- Antenna-only DRC: PASS — no antenna violations reported.
- Static IR analysis: completed; worst-case VDD drop 9.18 mV (0.77%) and VSS result 6.50 mV (0.54%) as reported.
- Density DRC: FAIL — six global density rules failed.
- Minimum-rule DRC: FAIL — the experimental filled GDS had numerous violations.
- Timing at a 1.5 ns target: FAIL — latest WNS -0.19 ns, TNS -3.78 ns, minimum period 1.68 ns, reported Fmax 594.48 MHz.

## Filler/seal-ring experiment

Experimental files `gcd_sealed.gds` and `gcd_filled.gds` were created under the local audit directory. They did not resolve the six density violations. The maximum DRC run on the filled version reported 8,970 errors. These are not signoff outputs and are not substituted for the original ORFS `6_final.gds` baseline.

## Scope

This is an educational flow-validation project, not a foundry signoff or tapeout claim.
