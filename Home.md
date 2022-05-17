# Getting Started

This page will take you through the basic steps involved in going from T1w and DWI images (NIFTI format) through preprocessing, tract determination, and statistical analysis. These steps, and relevant theory, are described in [this article](https://andrew.modelgui.org/pubs/reid_et_al_dwitracts_comms_biol_2022.pdf).

Note that in the below, shaded `text` refers to configuration parameters specified in JSON files (see "Configuration files" below).

# The Gist

Processing for dwi-tracts is done in three steps (refer to the publication for details):

1. **Preprocessing**: this step takes NIFTI-format DWI data, along with binarized ROI images, and runs:
* Eddy-current correction (eddy_correct)
* Extraction of mean B0 image
* Brain extraction (bet2)
* DTI estimation (dtifit)
* BedpostX
* ProbtrackX
* Generate affine (flirt) and nonlinear (fnirt) transforms between FA ↔ ICBM152
2. **Tract Determination**: this step uses the streamline distributions generated in (1) to estimate "core" spatial trajectories and tract-specific anisotropy (TSA)
3. **Statistical Analysis**: this step analyzes linear regression models with TSA as the outcome variable, and corrects for family-wise error

The steps you need to take are:

1. Copy the dwi-tracts repository to a new folder
2. Ensure your input data are organized and named in a way that is expected by Step 1 above. This organization is specified below.
3. Define your regions of interest (ROIs) as separate binarized NIFTI files, located in their own folder. 
4. Create a text file listing the names (without extensions) of these ROI files
5. Specify the three JSON-format configuration files
6. Run [run_bedpostx.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx.py); or, if you prefer the GPU version, run [bedpostx_preproc.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx_preproc.py), [run_bedpostx_gpu.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx_gpu.py), and [bedpostx_postproc.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx_postproc.py), sequentially
7. Run [run_probtrackx.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_probtrackx.py)
8. Using [Jupyter Notebook](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjq7drOz-b3AhU6gf0HHQaDBL0QFnoECAoQAQ&url=https%3A%2F%2Fjupyter.org%2F&usg=AOvVaw2CO9GvtNGTFyG73jZ1Pd1Y), open [Compute Tract Metrics.ipynb](https://github.com/neurocoglab/dwi-tracts/blob/master/Compute%20Tract%20Metrics.ipynb) and run each step sequentially
9. Using Jupyter Notebook, open [GLM Analysis.ipynb](https://github.com/neurocoglab/dwi-tracts/blob/master/GLM%20Analysis.ipynb) and run each step sequentially

# Configuration files

## Preprocessing

## Tract determination

## Statistical analysis

# File structure

Your input files must be structured and named in a predictable way, as specified below. (Note, this will support [BIDS](https://bids.neuroimaging.io/) input format in the near future).

## Input

### Preprocessing

Configurations for this step are specified in the "preprocessing" configuration file (see below).

The preprocessing scripts require all relevant data for [BedpostX](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide) processing. Data can be organized subject-first (`general.dir_format` = "subject_first") or modality-first (`general.dir_format` = "modality_first"). Default behaviour is modality-first. 

Folders must be structured hierarchically as:

* Modality-first: "`general.root_dir`/`general.convert_dir`/dwi/{subject_uid}/{data}"
* Subject-first: "`general.root_dir`/`general.convert_dir`/{subject_uid}/dwi/{data}"

{subject_uid} can have a prefix, specified by `general.prefix`.

{data} consists of:

* 4D diffusion-weighted image (NIFTI format, gzipped): "{subject_uid}`general.dwi_suffix`.nii.gz"
* Text file containing gradient orientation vectors (three values per line): "{subject_uid}`general.dwi_suffix`.bvec"
* Text file containing gradient magnitudes (one value per line): "{subject_uid}`general.dwi_suffix`.bval"

A sample **modality-first** input dataset would look like:

```
root_dir/
 ├── converted/
 │    ├── smri/
 │    ├── dwi/
 │         ├── sub0001/
 │         │    ├── sub0001-dwi.nii.gz
 │         │    ├── sub0001-dwi.bval
 │         │    └── sub0001-dwi.bvec
 │         ├─── sub0002/
 │              ├── sub0002-dwi.nii.gz
 │              ├── sub0002-dwi.bval
 │              └── sub0002-dwi.bvec
 │    
 ├── derived/
 ├── original/
 ├── metadata/
```
A sample **subject-first** input dataset would look like:

```
root_dir/
 ├── converted/
 │    ├── sub0001/
 │    │    ├── smri/
 │    │    ├── dwi/
 │    │         ├── sub0001-dwi.nii.gz
 │    │         ├── sub0001-dwi.bval
 │    │         └── sub0001-dwi.bvec   
 │    ├── sub0002/
 │         ├── smri/ 
 │         ├── dwi/
 │              ├── sub0002-dwi.nii.gz
 │              ├── sub0002-dwi.bval
 │              └── sub0002-dwi.bvec         
 │                 
 ├── derived/
 ├── original/
 ├── metadata/
```

Regions of interest (ROIs) are defined as binary masks in gzipped NIFTI format (nii.gz). All non-zero voxels will be treated as included in the ROI. For ProbtrackX processing, ROI files must be located in the directory specified by the "preprocessing" configuration parameter `probtrackx.roi_dir`. This can be outside the root directory.

### Tract determination

Configurations for this step are specified in the "tracts" configuration file (see below).

Output files produced by the preprocessing steps will be used as the input for the tract determination step (see below for details).

ROI files for this step must be located in the directory specified by the configuration parameters `general.rois_dir`. They must be identical to the ROIs used in the preprocessing step. This can be outside the root directory.

### Statistical analyses

Configurations for this step are specified in the "glm" configuration file (see below).

Output files produced by the tract determination step will be used as the input for the statistical analysis step (see below for details).

Metadata containing variables to be included in the GLM analyses must be provided in the form of CSV files, and located in a directory specified by configuration parameters `general.root_dir`/`general.metadata_dir`.

## Output

### Preprocessing

The `run_bedpostx.py` scripts  

### Tract determination

### Statistical analysis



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




