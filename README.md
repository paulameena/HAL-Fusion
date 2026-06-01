# HAL-Fusion

Agent-based model of cancer cell fusion dynamics, built on the [HAL (Hybrid Automata Library)](https://halloworld.org) framework.

## Overview

This model simulates a 2D spatial grid of three cell types:

| Type | Color | Description |
|------|-------|-------------|
| Parental | Green | Drug-sensitive cells |
| Resistant | Red | Drug-resistant cells |
| Fused | Yellow | Hybrid cells formed by cell fusion |

Each timestep, cells may **divide**, **die**, or **fuse** with a neighbor according to configurable probabilities. The model tracks population counts over time and can export CSVs and GIFs for downstream analysis.

## Project Structure

```
Fusion/src/Fusion/   Java source (SimpleFusion.java, FusionDrug.java)
HAL-master/          HAL library dependency
analysis/            Jupyter notebooks for result visualization
logs/                CSV output from simulation runs
sweep_SimpleFusion.sh  Parameter sweep script
```

## Running a Simulation

### Single run

```bash
java -cp "out/production/Fusion:out/production/HAL-Fusion:HAL-master/HalColorSchemes.jar" \
  Fusion.SimpleFusion <trace_interval> <gui> <replicates> <steps> <birth_prob> <death_prob> <fuse_prob>
```

Example:

```bash
java -cp "..." Fusion.SimpleFusion 50 false 3 5000 0.1 0.01 0.001
```

### Parameter sweep

Runs a full grid over birth, death, and fusion probabilities (64 combinations × 3 replicates by default):

```bash
bash sweep_SimpleFusion.sh
```

Output CSVs land in `logs/sweep/`.

## Parameters

| Parameter | Description | Default sweep values |
|-----------|-------------|----------------------|
| `BIRTH_PROB` | Probability a cell divides per step | 0.05, 0.1, 0.2, 0.4 |
| `DEATH_PROB` | Probability a cell dies per step | 0.001, 0.01, 0.05, 0.1 |
| `FUSE_PROB` | Probability two adjacent cells fuse per step | 0.00001, 0.0001, 0.001, 0.01 |

## Dependencies

- Java 8+
- [HAL library](https://halloworld.org) (included as `HAL-master/`)
- Python 3 + Jupyter + matplotlib (for `analysis/` notebooks)

## Citation

Adapted from HAL documentation. Model developed by Paulameena Shultes, Theory Division, 2024.
