# Measurement Reliability and the Interpretation of Cross-Modal Associations in Simultaneous Behavioral--EEG--fMRI Data

*A fully reproducible open-science repository for evaluating how
measurement reliability shapes the interpretation of cross-modal
associations in simultaneous behavioral--EEG--fMRI data.*

  ----------------------------- --------------------------------------------------------
  **Dataset**                   OpenNeuro gradCPT (simultaneous behavioral--EEG--fMRI)
  **Final analytical sample**   28 participants
  **Modalities**                Behavior • EEG • fMRI
  **Platform**                  Python • Jupyter Notebooks
  **License**                   MIT
  ----------------------------- --------------------------------------------------------

## Overview

This repository contains a fully reproducible statistical analysis of a
simultaneous behavioral--EEG--fMRI dataset acquired during the gradual
Continuous Performance Task (gradCPT). Rather than focusing solely on
whether behavioral, electrophysiological, and functional MRI measures
are correlated, the project addresses a broader methodological question:

> **Can cross-modal associations be meaningfully interpreted if the
> measurements themselves differ in their ability to preserve stable
> individual differences?**

The analytical framework separates three complementary components of
multimodal inference---group-level experimental effects, measurement
reliability, and cross-modal associations---and evaluates each
independently before integrating their results. This approach
demonstrates that reliable group effects do not necessarily imply
reliable individual-difference measures, and that cross-modal
associations should be interpreted in the context of empirical
measurement reliability.

The repository provides the complete inferential workflow, including
validated analytical inputs, reproducible Jupyter notebooks,
publication-ready figures, machine-readable result tables,
quality-control reports, and metadata.

## Dataset

The analyses are based on a publicly available simultaneous
behavioral--EEG--fMRI dataset acquired during the gradual Continuous
Performance Task (gradCPT). The source dataset is **OpenNeuro ds006040, version 1.0.2** (DOI: `10.18112/openneuro.ds006040.v1.0.2`).

The **final analytical sample** included **28 participants** with
repeated measurements across three task runs.

The repository integrates:

-   Behavioral measures (accuracy, reaction time, and signal-detection
    indices);
-   EEG participant-level NoGo--Go ERP measures (N2 and P3);
-   fMRI participant-level NoGo--Go effect-size estimates for preSMA and
    the right inferior frontal gyrus (rIFG).

The workflow begins from validated analytical inputs rather than raw
preprocessing outputs, allowing the complete statistical analysis to be
reproduced while keeping the repository focused on inferential analyses.

## Repository Structure

The repository separates analytical code, validated inputs, generated
outputs, figures, and project metadata to support transparent and
reproducible analyses.

``` text
multimodal-measurement-reliability/
├── notebooks/
│   ├── 01_reliability_pipeline.ipynb
│   └── 02_multimodal_results.ipynb
├── data/
│   ├── input/
│   └── output/
│       ├── tables/
│       ├── qc/
│       └── metadata/
├── figures/
├── environment.yml
├── CITATION.cff
├── LICENSE
└── README.md
```

## Analytical Workflow

The analysis is organized into three sequential stages:

1.  **Reliability estimation** using ICC, REML, bootstrap confidence
    intervals, optimization diagnostics, and leave-one-subject-out
    sensitivity analyses.
2.  **Group-level analyses** evaluating behavioral, EEG, and fMRI
    experimental effects using complementary statistical approaches.
3.  **Cross-modal integration**, where participant-level associations
    are interpreted together with empirical measurement reliability and
    attenuation due to measurement error.

This sequence ensures that multimodal associations are interpreted only
after the measurement properties of each modality have been established.

## Key Findings

-   Behavioral measures demonstrated high reliability across repeated
    task runs.
-   EEG measures showed positive but uncertain reliability.
-   Run-level fMRI ROI measures exhibited effectively zero detectable
    between-participant reliability.
-   Group-level effects and measurement reliability represented distinct
    properties of the data.
-   Cross-modal associations should be interpreted together with
    empirical estimates of measurement reliability rather than in
    isolation.

## Repository Outputs

The repository intentionally preserves the complete analytical record of
the project.

Generated outputs include:

-   publication-ready result tables;
-   machine-readable statistical outputs;
-   quality-control reports;
-   provenance and metadata files;
-   publication-quality figures.

These outputs are intended to support reproducibility, independent
verification, and downstream reuse. All outputs are generated
automatically by the notebooks; no exported tables or figures are edited
manually.

## Getting Started

### Requirements

-   Python 3.11
-   Conda or Miniconda

All dependencies are specified in `environment.yml`.

### Installation

``` bash
git clone https://github.com/MariiaKravetsPsy/multimodal-measurement-reliability.git
cd multimodal-measurement-reliability

conda env create -f environment.yml
conda activate multimodal-measurement-reliability
```

### Run the analyses

Execute the notebooks in the following order:

1.  `01_reliability_pipeline.ipynb`
2.  `02_multimodal_results.ipynb`

All tables, figures, metadata, and quality-control reports are generated
automatically during execution.

This repository is intended both as a companion to the associated
manuscript and as a reusable reference implementation for transparent
and reproducible multimodal data analysis.

For citation information, see `CITATION.cff`. Licensing information is
provided in `LICENSE`.
