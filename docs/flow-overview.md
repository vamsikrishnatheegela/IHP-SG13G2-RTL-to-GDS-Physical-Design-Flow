# Flow overview

This implementation followed the IHP SG13G2 GCD design in OpenROAD-flow-scripts.

1. Synthesis — RTL elaboration and technology mapping.
2. Floorplanning — die/core geometry and rows.
3. Power planning — power distribution network setup.
4. Placement — standard-cell placement and optimization.
5. CTS — clock distribution network construction.
6. Routing — global and detailed routing.
7. Parasitic extraction — interconnect RC estimation.
8. Timing analysis — setup/hold analysis using extracted information.
9. Stream-out — final GDSII generation.
10. Physical verification — LVS, antenna, density, and minimum-rule checks.

A completed stage does not automatically imply signoff. See the verification matrix in the main README.
