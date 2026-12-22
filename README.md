# HLTH-20052: Pure Lean 4 Formal Resolution of HLTH-20052: Grand Challenges in Global Eye Health and Vision Equity Governance

[![Verify Lean 4](https://github.com/sntntHb/hlth-20052-global-eye-health-challenges-lean4/actions/workflows/verify-lean4.yml/badge.svg)](https://github.com/sntntHb/hlth-20052-global-eye-health-challenges-lean4/actions/workflows/verify-lean4.yml)

Machine-checked, standalone **Lean 4** (`leanprover/lean4:v4.36.0`, zero external dependencies, `Init`-only) formalization addressing **HLTH-20052** (Jacqueline Ramke, Jennifer R. Evans, et al. (Grand Challenges in Global Eye Health study group), *"Grand Challenges in global eye health: a global prioritisation process using Delphi method"*, *The Lancet Healthy Longevity*, 2022, 3(1):e31–e41, `doi:10.1016/s2666-7568(21)00302-0`).

## Verification
```bash
lean -o GlobalEyeHealthChallengesResolution.olean GlobalEyeHealthChallengesResolution.lean
python3 verify_all.py
```
