# Run manifest

Fill in the exact values from the original workstation to make the run reproducible.

| Field | Recorded value |
|---|---|
| Host OS | Ubuntu 22.04.5 LTS |
| PDK | IHP SG13G2 |
| ORFS platform | ihp-sg13g2 |
| Design | gcd |
| Docker image tag | openroad/orfs:latest |
| Docker image digest | TODO — capture with `docker image inspect` |
| ORFS Git commit | TODO — capture with `git -C ~/VLSI/OpenROAD-flow-scripts rev-parse HEAD` |
| PDK release / commit | TODO — capture from local PDK checkout |
| Design config | `designs/ihp-sg13g2/gcd/config.mk` |
| Clock target used in audit | 1.5 ns |
| Final baseline GDS | `results/ihp-sg13g2/gcd/base/6_final.gds` |

## Main implementation command

```bash
cd ~/VLSI/OpenROAD-flow-scripts/flow
./util/docker_shell -- make DESIGN_CONFIG=designs/ihp-sg13g2/gcd/config.mk
```

## Notes

The original RTL, SDC, config file, raw reports, and binary outputs still need to be copied from the Ubuntu workstation. Do not fill missing revision identifiers by guessing.
