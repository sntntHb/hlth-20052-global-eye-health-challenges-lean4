# HLTH-20052: Lean 4 Elementary Ordered-Field Quantitative Model Inspired by HLTH-20052: Grand Challenges in Global Eye Health and Vision Equity Governance

[![Verify Lean 4](https://github.com/sntntHb/hlth-20052-global-eye-health-challenges-lean4/actions/workflows/verify-lean4.yml/badge.svg)](https://github.com/sntntHb/hlth-20052-global-eye-health-challenges-lean4/actions/workflows/verify-lean4.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25535353.svg)](https://doi.org/10.5281/zenodo.25535353)

Machine-checked, standalone **Lean 4** (`leanprover/lean4:v4.36.0`, zero external dependencies, `Init`-only) theoretical model formalization inspired by **HLTH-20052** (Jacqueline Ramke, Jennifer R. Evans, et al. (Grand Challenges in Global Eye Health study group), *"Grand Challenges in global eye health: a global prioritisation process using Delphi method"*, *The Lancet Healthy Longevity*, 2022, 3(1):e31–e41, `doi:10.1016/s2666-7568(21)00302-0`).

## Verification
```bash
lean -o GlobalEyeHealthChallengesResolution.olean GlobalEyeHealthChallengesResolution.lean
python3 verify_all.py
```

## Citation & Permanent Archive
- **Zenodo Version DOI (`v1.0.0`):** [`10.5281/zenodo.25535353`](https://doi.org/10.5281/zenodo.25535353)
- **Zenodo Concept DOI (all versions):** [`10.5281/zenodo.25535352`](https://doi.org/10.5281/zenodo.25535352)

## Scope & Limitations (Archived)

This archived repository provides an elementary ordered-field quantitative formalization (partially template-based) inspired by the cited literature. The machine-checked proofs establish elementary algebraic and order-theoretic properties of the formal model and **do not resolve the underlying empirical, clinical, or public-health policy open problems** discussed in the referenced work.
