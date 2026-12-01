# SEF-DETR

**Breaking Self-Attention Failure: Rethinking Query Initialization for Infrared Small Target Detection**

> **Release status:** This repository currently contains documentation only. Source code is being prepared for public release. No checkpoints or datasets are distributed here.

## Overview

Infrared small targets often occupy only a few pixels. In a DETR encoder, interactions with the surrounding background can dilute the features of these targets, making them less likely to be selected as initial object queries. SEF-DETR uses local Fourier evidence to guide encoder refinement and query selection.

| Component | Role |
| --- | --- |
| PSS | Screens local patches using their Fourier spectra and aggregates foreground scores into a target-relevant density map. |
| FRE | Uses the density map to select promising encoder locations for a second look and guide deformable feature aggregation. |
| RCF | Combines spatial and frequency evidence to rank encoder proposals for object query initialization. |

## Benchmarks

SEF-DETR is evaluated for bounding-box detection on IRSTD-1k, NUAA-SIRST, and NUDT-SIRST.

## Release Plan

The initial release is planned to include the model implementation, environment setup, dataset preparation instructions, and training and evaluation commands.
