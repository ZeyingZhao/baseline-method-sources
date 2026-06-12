# baseline-method-sources

This repository provides the source information for the publicly available baseline implementations used in the comparative study of the manuscript:

**A diversity-aware batch active learning strategy for Kriging-based structural reliability analysis**

## Scope

This repository is intended to document the public sources of the external baseline methods used for comparison. It does **not** contain the implementation of the proposed AK-MCS-CFOA method.

The proposed method is implemented according to the workflow described in the manuscript and is available from the corresponding author upon reasonable request and institutional approval.

## Contents

- `method_sources.csv`: source list of the external baseline implementations used in the comparative study.

## Included external baseline sources

The repository records the public implementation sources for:

- AK-MCS
- AK-SS
- PAK-Bn
- HHs-AK-PSO

MCS is a local classical Monte Carlo baseline and is therefore not associated with an external source repository.

## Notes

The listed repositories are external open-source implementations. In the comparative experiments, only the limit-state functions, input distributions, and problem-specific interfaces were adapted to match the numerical examples in the manuscript.
