# Getting Started

This page will take you through the basic steps involved in going from T1w and DWI images (NIFTI format) through preprocessing, tract determination, and statistical analysis. These steps, and relevant theory, are described in [this article](https://andrew.modelgui.org/pubs/reid_et_al_dwitracts_comms_biol_2022.pdf).

Note that in the below, shaded `text` refers to configuration parameters specified in JSON files (see "Configuration files" below).

# File structure

Your input files must be structured and named in a predictable way, as specified below. (Note, this will support [BIDS](https://bids.neuroimaging.io/) input format in the near future).

## Input

The preprocessing scripts require all relevant data for [BedpostX](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide) processing. Data can be organized subject-first (`general` > `dir_format` = "subject_first") or modality-first (`general` > `dir_format` = "modality_first").

### Imaging data

### Regions of interest

## Output

### Preprocessing

### Tract determination

### Statistical analysis

# Configuration files

## Preprocessing

## Tract determination

## Statistical analysis

# Preprocessing steps

## BedpostX

### Local

### Scheduler

### GPU

## ProbtrackX

### Local

### Scheduler

### GPU

# Tract determination

## Jupyter Notebook

# Statistical analysis

## Jupyter Notebook




