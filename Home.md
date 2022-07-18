This page will take you through the basic steps involved in going from T1w and DWI images (NIFTI format) through preprocessing, tract determination, and statistical analysis. These steps, and relevant theory, are described in [this article](https://andrew.modelgui.org/pubs/reid_et_al_dwitracts_comms_biol_2022.pdf).

# The Gist

Processing for dwi-tracts is done in three steps (refer to the publication for details):

1. **Preprocessing**: this step takes NIFTI-format DWI data, along with binarized ROI images, and runs:
    * Eddy-current correction ([eddy_correct](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/eddy))
    * Extraction of mean B0 image
    * Brain extraction ([bet2](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BET/UserGuide))
    * DTI estimation ([dtifit](https://users.fmrib.ox.ac.uk/~behrens/fdt_docs/fdt_dtifit.html))
    * [BedpostX](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide)
    * ProbtrackX
    * Generate affine ([flirt](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FLIRT)) and nonlinear ([fnirt](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FNIRT)) transforms between FA ↔ ICBM152
2. **Tract Determination**: this step uses the streamline distributions generated in to estimate (1) "core" spatial trajectories and (2) tract-specific anisotropy (TSA)
3. **Statistical Analysis**: this step analyzes linear regression models with TSA as the outcome variable, and corrects for family-wise error

The actions you need to take are:

1. Copy the dwi-tracts repository to a new folder
2. Ensure your input data are organized and named in a way that is expected by Step 1 above. This organization is specified [below](#input).
3. Define your regions of interest (ROIs) as separate binarized NIFTI files, located in their own folder
4. Create a text file listing the names (without extensions) of these ROI files
5. Specify the three JSON-format configuration files
6. Run [run_bedpostx.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx.py); or, if you prefer the GPU version, run [run_bedpostx_preproc.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx_preproc.py), [run_bedpostx_gpu.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx_gpu.py), and [run_bedpostx_postproc.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx_postproc.py), sequentially
7. Run [run_probtrackx.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_probtrackx.py)
8. Using [Jupyter Notebook](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjq7drOz-b3AhU6gf0HHQaDBL0QFnoECAoQAQ&url=https%3A%2F%2Fjupyter.org%2F&usg=AOvVaw2CO9GvtNGTFyG73jZ1Pd1Y), open [Compute Tract Metrics.ipynb](https://github.com/neurocoglab/dwi-tracts/blob/master/Compute%20Tract%20Metrics.ipynb) and run each step sequentially
9. Using Jupyter Notebook, open [GLM Analysis.ipynb](https://github.com/neurocoglab/dwi-tracts/blob/master/GLM%20Analysis.ipynb) and run each step sequentially

**NOTE**: Steps 6 and 7 are computationally expensive, and it is recommended to run them on a compute cluster.

# Configuration

Configuration files specify all aspects of the processing, including path specification for data input/output, parameters to the various processes, the statistical models to analyze, etc. There are three configuration files, for each of the three main steps. They are specified in [JSON](https://en.wikipedia.org/wiki/JSON) format. 

Specific files are described below. Parameters specified in these files are referred to in shaded text in subsequent sections, as `preproc`, `tracts`, and `glm`. Dot notation is used to indicate hierarchy; i.e., `preproc.general.root_dir`.

## Preprocessing

Detailed description [here](Preprocessing-Configuration-File).

A skeleton preprocessing configuration file is provided [here](https://github.com/neurocoglab/dwi-tracts/blob/master/project/config_preprocess.json). It has four components:

* **general**: These are general parameters, specifying file I/O paths, file naming components (e.g., `preproc.general.prefix` inserts the given text into the file name when loading input data), and runtime behaviour (e.g., `preproc.general.verbose` indicates that the scripts should write a lot of text to the console)
* **bedpostx**: These are parameters that specify information critical for all preprocessing steps up to and including the bedpostx call
* **probtrackx**: These are parameters that specify information critical for the probtrackx step; many are parameters to be passed to the executable
* **scheduler**: These parameters specify whether/how to run scheduler jobs, typically on a [compute cluster](https://en.wikipedia.org/wiki/Computer_cluster)

## Tract Determination

Detailed description [here](Tracts-Configuration-File).

A skeleton preprocessing configuration file is provided [here](https://github.com/neurocoglab/dwi-tracts/blob/master/project/config_tracts.json). It has six components:

* **general**: These are parameters specifying general properties, such as file I/O paths and execution behaviour
* **average_tracts**: These parameters control the tract averaging step
* **gaussians**: These parameters control generation of the spatial uncertainty field (Phi, or <img src="https://render.githubusercontent.com/render/math?math=%5CPhi" />, in the original article)
* **average_directions**: These parameters control the estimation of average streamline orientations
* **tract_metrics**: These parameters control the estimation of tract metrics, such as FA
* **dwi_regressions**: These parameters specify estimation of the TSA metric

## Statistical Analysis

Detailed description [here](GLM-Configuration-File).

A skeleton preprocessing configuration file is provided [here](https://github.com/neurocoglab/dwi-tracts/blob/master/project/config_glm.json). It has three components:

* **general**: These parameters specify general properties such as file I/O (including the location of metadata for analysis)
* **glm**: GLM specifications are provided here
* **traces**: These parameters control the extraction of tracts for GLM analysis, such as tract threshold `glm.general.tract_threshold` and false discovery rate error correction method `glm.general.fdr_method`

# Input

Your input files must be structured and named in a predictable way, as specified below. (Note, this will support [BIDS](https://bids.neuroimaging.io/) input format in the near future).

## Preprocessing

### Image Data

The preprocessing scripts require all relevant neuroimaging data for [BedpostX](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide) processing. Data can be organized subject-first (`preproc.general.dir_format` = "subject_first") or modality-first (`preproc.general.dir_format` = "modality_first"). Default behaviour is **modality-first**. 

Folders must be structured hierarchically as:

* Modality-first: "`preproc.general.root_dir`/`preproc.general.convert_dir`/dwi/{subject_uid}/{data}"
* Subject-first: "`preproc.general.root_dir`/`preproc.general.convert_dir`/{subject_uid}/dwi/{data}"

{subject_uid} can have a prefix, specified by `preproc.general.prefix`.

{data} consists of:

* 4D diffusion-weighted image (NIFTI format, gzipped): "{subject_uid}`preproc.general.dwi_suffix`.nii.gz"
* Text file containing gradient orientation vectors (three values per line): "{subject_uid}`preproc.general.dwi_suffix`.bvec"
* Text file containing gradient magnitudes (one value per line): "{subject_uid}`preproc.general.dwi_suffix`.bval"

A sample **modality-first** input dataset (with `preproc.general.dwi_suffix` = "-dwi") would look like:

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

### Subjects

Subjects to be processed must be provided in a text file with no header, and one ID per line. This is specified by `preproc.general.subjects_file`. Do _not_ include the prefix in these IDs.

### Regions of Interest

Regions of interest (ROIs) for ProbtrackX streamline generation are defined as binary masks in gzipped NIFTI format (nii.gz). All non-zero voxels will be treated as included in the ROI. 

ROI files must be located in the directory specified by `preproc.probtrackx.roi_dir`. This can be outside the root directory. 

ROIs to be included for a specific run (i.e., network) must be provided as a text file with no header, and one ROI per line, without path or extension. This file is specified as `preproc.probtrackx.roi_list`.

## Statistical Analysis

**Covariates** for GLM analysis must be provided as a comma-separated values ([CSV](https://en.wikipedia.org/wiki/Comma-separated_values)) file, located at `glm.general.covariates_file`. The file must have a header line, and a column named "Subject" containing subject identifiers matching the folder names above. Variables can be continuous or categorical; in the latter case, the variable needs to be specified as described [below](#statistical-analysis-3).

# Output

## Preprocessing

Preprocessing scripts generate output in a folder specified by "`preproc.general.root_dir`/`preproc.general.deriv_dir`". This output is subject-first. If `preproc.general.session` is defined, an additional session subdirectory will be generated in each subject directory.

The folder structure looks like this:

```
root_dir/
 ├── converted/                
 ├── derived/
 │    ├── sub0001/
 │    │    ├── session?
 │    │         ├── dwi/
 │    │              ├── bedpostX/
 │    │              │    └── {files}
 │    │              ├── probtrackX/
 │    │              │    ├── network1/
 │    │              │    │     ├── roi1/
 │    │              │    │          └── {files}
 │    │              │    │     ├── roi2/
 │    │              │    │          └── {files}
 │    │              │    ├── network2/
 │    │              │    
 │    │              ├── reg3G/
 │    │              │    └── {files}
 │    │              └── {files}
 │    │
 │    ├── sub0002/
 │
 ├── original/
 ├── metadata/
```
Files contained in each subject directory are:

1. **dwi/**
    * Brain extracted (bet) images
    * DTI images (output of [dtifit](https://users.fmrib.ox.ac.uk/~behrens/fdt_docs/fdt_dtifit.html)), with prefix "dti_"
    * eddy.ecclog, the log produced by eddy_correct
2. **dwi/bedpostX/**
    * nodif_brain.nii.gz, a merged image with all B0 acquisitions from the input diffusion-weighted image, after brain extraction
    * nodif_brain_mask.nii.gz, a binarized mask for the same
    * Copies of the bvecs and bvals files
    * BedpostX output files (details [here](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide#BEDPOSTX))
3. **dwi/probtrackX/{network_name}/{roi}/**
    * NOTE: The network name is specified by `preproc.probtrackx.network_name`. There will be one subdirectory for each call to "run_probtrackx.py", with different "networks" or sets of ROIs. Within in network subdirectory, there will be N subdirectories, where N is the number of ROIs in the network
    * ProbtrackX output files corresponding to a run with this ROI as seed, and all others as targets (details [here](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide#ProbtrackX_outputs))
4. **reg3G/**
    * FA_lin2Mean3G.mat, the affine transform produced by FLIRT, for the linear registration of this subject's fractional anisotropy (FA) image from native to ICBM152 space
    * FA_lin2Mean3G.nii.gz, the subject's FA image in ICBM152 space (linear registration with FLIRT)
    * FA_nlin2Mean3G.nii.gz, the subject's FA image in ICBM152 space (nonlinear registration with FNIRT)
    * FA_warp2Mean3G.nii.gz, the warp field produced by FNIRT, for the nonlinear registration of this subject's fractional anisotropy (FA) image from native to ICBM152 space
    * Mean3G_warp2FA.nii.gz, the inverse warp field, transforming from ICBM152 to native space 

## Tract Determination

### Sample Output

Sample-wise output for the tract determination step will be written to the folder specified by `tracts.general.tracts_dir`/`tracts.general.network_name`. Here, the network name must match a network produced in the preprocessing step. This directory is absolute rather than relative, and is typically outside the root directory for preprocessing (`preproc.general.root_dir`). 

The folder structure looks like this:

```
tracts_dir/
 ├── network1/
 │     ├── average/
 │     │    ├── avr_bin_tract_counts_{roi1}_{roi2}.nii.gz
 │     │    └── avr_min_tract_counts_{roi1}_{roi2}.nii.gz
 │     ├── avrdir/
 │     │    └── avrdir_{roi1}_{roi2}.nii.gz
 │     ├── debug/
 │     ├── dist/
 │     │    ├── tract_dist_bidir_{roi1}_{roi2}.nii.gz
 │     │    └── tract_dist_{roi1}_{roi2}.nii.gz
 │     ├── figures/
 │     ├── final/
 │     │    ├── tract_final_bidir_{roi1}_{roi2}.nii.gz
 │     │    ├── tract_final_norm_{roi1}_{roi2}.nii.gz
 │     │    ├── tract_final_{roi1}_{roi2}.nii.gz
 │     │    └── tract_final_norm_{roi1}_{roi2}.nii.gz
 │     ├── final.failed/
 │     │    ├── tract_final_norm_{roi1}_{roi2}.nii.gz
 │     │    └── tract_final_{roi1}_{roi2}.nii.gz
 │     ├── gaussians/
 │     │    ├── gauss_max_{roi1}_{roi2}_ab.nii.gz
 │     │    └── gauss_max_{roi1}_{roi2}_ba.nii.gz
 │     ├── gaussians.failed/
 │     │    ├── gauss_max_{roi1}_{roi2}_ab.nii.gz
 │     │    └── gauss_max_{roi1}_{roi2}_ba.nii.gz
 │     ├── log/
 │     │    ├── failed
 │     │    ├── success
 │     │    └── violations
 │     ├── polylines/
 │     │    └── maxes_{roi1}_{roi2}_sm{k}.poly3d
 │     ├── tsa_avr/
 │     │    └── tsa_avr_{roi1}_{roi2}.nii.gz
 │     ├── pass_fail.net
 │     ├── stats_tsa.csv
 │     ├── subjects_avr_{network}.list
 │     └── {other files?}
 ├── network2/

```
Files contained in each subject directory are:
1. **average/**
    * avr_bin*.nii.gz, streamline counts for each ROI pair, averaged across participants by (1) binarizing with a threshold and (2) obtaining the proportion of subjects where each voxel value is > 1
    * avr_min*.nii.gz, streamline counts for each ROI pair, averaged across participants by taking the minimum across the two directions A→B and B→A.
2. **avrdir/**
    * avrdir*.nii.gz, 4D image files for eaxch ROI pair, where each voxel contains the average streamline orientation across all subjects (constrained to be in the positive direction)
3. **debug/**
    * Miscellaneous output used for debugging, where `tracts.general.debug` is set to true
4. **dist/**
    * tract_dist*.nii.gz, discrete tract distance estimates for each ROI pair (unidirectional tract), generated using a flood-fill approach
    * tract_dist_bidir*.nii.gz, discrete tract distance estimates for each ROI pair (bidirectional tract, direction A→B), generated using a flood-fill approach
5. **figures/**
    * Various PNG or SVG images containing figures produced by the tract generation process; e.g., TSA distribution histograms
6. **final/**
    * tract_final*.nii.gz, the final tract (P_ab-tract), for each ROI pair, generated as the product of the uncertainty field Phi (Φ) with the average bidirectional distribution
    * tract_final_norm*.nii.gz, the same but normalized to [0,1] at each discrete distance along the tract
7. **final.failed/**
    * Same as (6) but for tracts that have failed
8. **gaussians/**
    * gauss_max*ab.nii.gz, Gaussian uncertainty field Phi (Φ), for each ROI pair (direction A→B) generated from core polylines
    * gauss_max*ba.nii.gz, same, but for direction B→A
9. **gaussians.failed/**
    * Same as (8) but for tracts that have failed
10. **log/**
    * failed, count of failed tracts for each ROI pair, and each run
    * success, count of successful tracts for each ROI pair, and each run
    * violations, count of constraint violations for each ROI pair, and each run
11. **polylines/**
    * maxes_*_sm{k}.poly3d, core polylines generated for each ROI pair, with spatial smoothing across k vertices. This file is in native [ModelGUI](http://www.modelgui.org/) format
12. **tsa_avr/**
    * tsa_avr*.nii.gz, tract-specific anisotropy (TSA), averaged across all subjects
13. pass_fail.net, [Pajek](http://mrvar.fdv.uni-lj.si/pajek/)-format graph file (can be opened in ModelGUI) with edges weighted by whether they passed (1) or failed (0)
14. stats_tsa.csv, summary statistics (mean, standard deviation) of TSA for each ROI pair, across all subjects
15. subjects_avr_{network}.list, list of subject IDs for subjects used in tract determination

### Subject Output

TSA values are generated per subject. Subject-wise output will be written to the preprocessing output folder `preproc.general.root_dir`/`preproc.general.deriv_dir`, under an additional subdirectory called "regress_dwi".

The folder structure looks like this:

<pre><code>
root_dir/
 ├── converted/                
 ├── derived/
 │    ├── sub0001/
 │    │    ├── session?
 │    │         ├── dwi/
 │    │              ├── bedpostX/
 │    │              ├── probtrackX/
 │    │              ├── reg3G/
 │    │              ├── <b>regress_dwi/</b>
 │    │              │    ├── network1
 │    │              │    │     ├── betas_mni_{roi1}_{roi2}.nii.gz
 │    │              │    │     └── betas_mni_sm_{k}um_{roi1}_{roi2}.nii.gz
 │    │              │    ├── network2
 │    │              │
 │    │              └── {files}
 │    │
 │    ├── sub0002/
 │
 ├── original/
 ├── metadata/
</pre></code>
These files are:

1. betas_mni*.nii.gz, vertex-wise TSA values for this subject
2. betas_mni_sm_{k}um*.nii.gz, vertex-wise TSA values for this subject, smoothed with a k μm kernel

## Statistical Analysis

### Sample Output

Sample-wise output for the statistical analysis step will be written to the same subfolder as the tract determination step, specified by `tracts.general.tracts_dir`/`tracts.general.network_name`/`glm.general.glm_output_dir`. Each individual GLM (see [below](#2-fit-glms)) will produce output in a subfolder of this with the same name as the GLM. 

The folder structure looks like this:

```
glms/
 ├── glm-1/
 │     ├── coef/
 │     │     ├── {tract_name}_Intercept.nii.gz
 │     │     ├── {tract_name}_{factor}.nii.gz
 │     │ 
 │     ├── figures/
 │     │     ├── data/
 │     │     │     ├── lines_{factor}_{method}.{csv}
 │     │     │     ├── scatter_{factor}_{tract_name}_{method}.csv
 │     │     │     ├── violin_{factor}_{tract_name}_{method}.csv
 │     │     |
 │     │     ├── lines_{factor}_{method}.{png|pdf|ps|eps|svg}
 │     │     ├── scatter_{factor}_{tract_name}_{method}.{png|pdf|ps|eps|svg}
 │     │     ├── violin_{factor}_{tract_name}_{method}.{png|pdf|ps|eps|svg}
 │     │ 
 │     ├── pajek
 │     │     ├── {stat}_{factor}_{neg|pos}.net
 │     │ 
 │     ├── pval
 │     │     ├── {tract_name}_{factor}.nii.gz
 │     │     ├── fdr_{tract_name}_{factor}.nii.gz
 │     │     ├── sigfdr_{tract_name}_{factor}.nii.gz
 │     │ 
 │     ├── pval-{method}
 │     │     ├── {tract_name}_{factor}.nii.gz
 │     │ 
 │     ├── resid
 │     │     ├── {tract_name}.nii.gz
 │     │ 
 │     ├── summary-{method}
 │     │     ├── resids_{tract_name}.csv
 │     │     ├── stats_{tract_name}.csv
 │     │     ├── tcounts-rft.csv
 │     │ 
 │     ├── tval
 │     │     ├── {tract_name}_Intercept.nii.gz
 │     │     ├── {tract_name}_{factor}.nii.gz
 │     │ 
 │     └── tval-{method}
 │           ├── {tract_name}_{factor}.nii.gz
 │      
 ├── glm-2/
 │     ├──
...
```
Files contained in each subject directory are:

1. **coef/**
    * Beta coefficient images for each tract and each factor, plus the intercept if included in the model. If `glm.general.standardized_beta` is true, these coefficients will be [standardized](https://en.wikipedia.org/wiki/Standardized_coefficient).
2. **figures/**
    * lines_{factor}_{method}.{png|pdf|ps|eps|svg}, these are trace-wise t-statistics plotted as stacked line plots, one for each factor. Plots for uncorrected and 1D-RFT-corrected statistics (indicated by "method") will be saved. The extension indicates the image format, determined by the "image_format" parameter (see [below](#7-generate-scatter-and-violin-plots)).
    * scatter_{factor}_{tract_name}.{png|pdf|ps|eps|svg}, these are scatterplots for significant positive and/or negative effects of "factor", where this is a continuous variable. The associated linear fit line and 95% confidence intervals will also be plotted. One plot is produced for each tract with a significant 1D-RFT cluster. If "factor" is an interaction (indicated by containing an asterisk "*", see [below](#2-fit-glms)) with two levels, two scatterplots and associated fit lines will be plotted, with different colours and an associated legend.
    * violin_{factor}_{tract_name}.{png|pdf|ps|eps|svg}, these are violin plots for significant positive and/or negative effects of "factor", where this is a categorical variable. 
3. **figures/data/**
    * lines_{factor}_{method}.csv, this contains the thresholded trace-wise t-statistics used to produce the figures of the same name, for the specified correction method.
    * scatter_{factor}_{method}.csv, this contains a table (with header) from values used to produce the figures of the same name, for the specified correction method. Columns are: Effect direction (positive/negative), X (factor) values, and Y (TSA) values.
    * violin_{factor}_{method}.csv, this contains a table (with header) from values used to produce the figures of the same name, for the specified correction method. Columns are: Effect direction (positive/negative), factor level, and Y (TSA) values.
4. **pajek/**
    * {stat}__{factor}_{neg|pos}.net, these are [Pajek graph format](https://gephi.org/users/supported-graph-formats/pajek-net-format/) files, representing the source network as a set of graph vertices (one per ROI) and edges. Edges will will be associated with weights representing "stat". The stat "tsum-rft" indicates the the sum of t-statistics within significant 1D-RFT clusters. Separate graphs will be produced for positive and negative effects.
5. **pval/**
    * {tract_name}_{factor}.nii.gz, these are image files containing uncorrected p-values associated with t statistics, testing the "factor" coefficient against the null hypothesis.
    * fdr_{tract_name}_{factor}.nii.gz, same as previous but containing FDR-corrected p-values, determined by `glm.general.fdr_method`. 
    * sigfdr_{tract_name}_{factor}.nii.gz, same as previous but thresholded at `glm.general.fdr_alpha`.
6. **pval-{method}/**
    * {tract_name}_{factor}.nii.gz, same as (5), except p-values have been corrected by "method"; e.g., "rft_thr50" indicates that 1D-RFT correction was applied, after an initial tract threshold of 0.50.
7. **resid/**
    * {tract_name}.nii.gz, this is a 4D image where each voxel contains a vector of size N (sample size) representing the GLM residual error.
8. **summary-{method}/**
    * resids_{tract_name}.csv, summarized residuals, projected onto each distance *d* for the given tract.
    * stats_{tract_name}.csv, summarized statistics, projected onto each distance *d* for the given tract.
    * tcounts-rft.csv, contains the t count, sum, max, and mean for each ROI pair, factor, and effect direction (pos/neg).
9. **tval/**
    * {tract_name}_{factor}.nii.gz, these are image files containing t statistics testing the "factor" coefficient against the null hypothesis. They will be thresholded by `glm.general.tract_threshold` but not by statistics.
    * {tract_name}_Intercept.nii.gz, same for the intercept term
10. **tval-{method}/**
    * {tract_name}_{factor}.nii.gz, these are image files containing t statistics testing the "factor" coefficient against the null hypothesis. Voxels at each distance will contain the summarized t statistic, corrected and thresholded at p_rft < alpha and p_fdr < `glm.traces.fdr_alpha` (see original article for details).

# Running

## Preprocessing

Preprocessing can be run locally or remotely on a compute cluster (recommended for large datasets). The following assumes that the data organization and configuration files are properly set as explained above. Preprocessing requires a Linux-based OS and an installation of [FSL](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation) version 6+. A Python 3 installation is also required ([Anaconda](https://www.anaconda.com/products/distribution) is recommended for the next steps).

Note that the BedpostX preprocessing step only needs to be run once. The ProbtrackX step can be run multiple times, once for each network you want to look at. As such, you can create multiple configuration files, one for each network.

### Local

1. Set `preproc.scheduler.submit` = false
2. Open a terminal window and cd to the main repository directory
3. Run [run_bedpostx_subjects.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx_subjects.py), passing the preprocessing configuration file as an argument:

```
python preprocess/run_bedpostx_subjects.py project/config_preprocess.json
```

4. Wait...
5. Run [run_probtrackx_subjects.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_probtrackx_subjects.py), passing the preprocessing configuration file as an argument:

```
python preprocess/run_probtrackx_subjects.py project/config_preprocess_{network}.json
```
6. Wait some more...
7. Repeat (5 & 6) for any additional networks

### Remote

Ensure that your compute cluster has the following installed (you may need to load the relevant [modules](http://modules.sourceforge.net/), consult your sysadmin):

* FSL version 6+
* Python 3

And the following uploaded:

* The dwi-tracts repository, including configuration files
* The relevant input data, as described above

**NOTE**: Test runs (e.g., with single subjects) are recommended to ensure the processing is working, the walltimes and memory allocations are adequate, and to avoid submitting oodles of jobs that annoy your colleagues, etc. Not that I've ever experienced this :grimacing:.

The steps are as follows (depending on whether you are running on a CPU or GPU cluster):

1. Set `preproc.scheduler.submit` = true
2. Set `preproc.scheduler.command` to the job submission command for your scheduler (this is "sbatch" for [SLURM](https://slurm.schedmd.com/sbatch.html))

**BedpostX steps**: via a **CPU queue** (single pass):

3. Set up the parameters in [bedpostx_job.sh](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/bedpostx_job.sh) to specify the queue, walltime, memory, etc. You may want to consult your sysadmin for advice on this.
4. Start an [SSH](https://en.wikipedia.org/wiki/Secure_Shell) session and cd to the main repository directory
5. Run [run_bedpostx_subjects.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx_subjects.py):

```
python preprocess/run_bedpostx_subjects.py project/config_preprocess.json
```

**BedpostX steps**: via a **GPU queue** (three passes):

3. Set up the parameters in [bedpostx_preproc_job.sh](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/bedpostx_preproc_job.sh), [bedpostx_gpu_job.sh](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/bedpostx_gpu_job.sh), [bedpostx_postproc_job.sh](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/bedpostx_postproc_job.sh) to specify the queue, walltime, memory, etc. You may want to consult your sysadmin for advice on this.
4. Start an SSH session and cd to the main repository directory
5. Run [run_bedpostx_subjects.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx_subjects.py), passing the configuration file and "preproc" as arguments (first pass):

```
python preprocess/run_bedpostx_subjects.py project/config_preprocess.json preproc
```
6. Wait for all jobs to finish (for SLURM, use [squeue](https://slurm.schedmd.com/squeue.html))
7. Run [run_bedpostx_subjects.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx_subjects.py), passing the configuration file and "gpu" as arguments (second pass):

```
python preprocess/run_bedpostx_subjects.py project/config_preprocess.json gpu
```
8. Wait for all jobs to finish (for SLURM, use [squeue](https://slurm.schedmd.com/squeue.html))
9. Run [run_bedpostx_subjects.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_bedpostx_subjects.py), passing the configuration file and "postproc" as arguments (third pass):

```
python preprocess/run_bedpostx_subjects.py project/config_preprocess.json postproc
```
**ProbtrackX step** (CPU only):

10. Set up the parameters in [probtrackx_job.sh](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/probtrackx_job.sh) to specify the queue, walltime, memory, etc. You may want to consult your sysadmin for advice on this.
11. Run [run_probtrackx_subjects.py](https://github.com/neurocoglab/dwi-tracts/blob/master/preprocess/run_probtrackx_subjects.py), passing the configuration file as an argument:

```
python preprocess/run_probtrackx_subjects.py project/config_preprocess_{network}.json
```
12. Repeat (11) for any additional networks

**NOTE**: A GPU version of ProbtrackX exists and will hopefully soon be supported.

## Tract determination

Tract determination steps are performed in the Python environment. They are available as a [Jupyter Notebook](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/what_is_jupyter.html) called [Compute Tract Metrics.ipynb](https://github.com/neurocoglab/dwi-tracts/blob/master/Compute%20Tract%20Metrics.ipynb), that can be edited and executed in a browser window. These steps can also be run from a Python console, or embedded in a script.

The steps, which must be run sequentially, are elaborated below:

### 1. Initialization

Tract determination steps are run via a Python class called `DwiTracts`, which is instantiated with a set of parameters loaded from a JSON configuration file:

```python
import json
from dwitracts.main import DwiTracts
import dwitracts.plot as plot

# Initialize a DwiTract project
config_file = 'project/config_tracts.json'

with open(config_file, 'r') as myfile:
    params = json.loads(myfile.read())

my_dwi = DwiTracts( params )

assert my_dwi.initialize()
```

The call to `initialize()` will attempt to set up all relevant information in the object, including input and output directories, subject lists, and ROI pairings. Any output directories that do not exist will be created. If output has already been generated, this method will update the object to reflect this. It will return False, and thus result in an `AssertionError`, if issues are encountered.

### 2. Bidirectional Average Distributions

Once initialized, average streamline probabilities (across all subjects) can be computed between each ROI pair, in each direction:

```python
# Compute bidirectional average distributions for each tract ([AB + BA] / 2)

assert my_dwi.compute_bidirectional_averages( verbose=True, clobber=True, debug=True )

```
These unidirectional averages are converted to bidirectional in two ways: (1) binarize the streamline counts by some threshold and count the subjects where voxel=1 for both directions, or (2) average the minimal streamline count for both directions. The output of this function is written to the "average" subfolder.

### 3. Tract Distances

Discrete tract distances are estimated starting at a seed ROI A and ending at a target ROI B, using a flood-fill approach. Voxels neighbouring A are assigned a value of 1, voxels neighbouring these are assigned 2, and so on. This is done in both directions.

```python
# Compute tract distances (A->B and B->A) for each tract

assert my_dwi.compute_tract_distances( verbose=True, clobber=True, debug=True )
```
The output of this function is written to the "dist" subfolder.

### 4. Tract estimation

The next step generates 3D polylines estimating the "core" trajectory of a tract AB. Starting at distance 1, the voxel with maximal average streamline count is identified and its center point becomes the first vertex of the polyline. This is iterated across distances, subject to distance and angle constraints to prevent unrealistic trajectories. Polylines are generated in both directions (A→B and B→A).

These unidirectional polylines are used to generate an uncertainty field (Φ), which is an anisotropic Gaussian projected from each polyline segment. Finally, Φ is multiplied with the streamline average to obtain a "final" unidirectional tract estimate. 

This is all accomplished with the following command:

```python
# Generate core polylines, gaussian uncertainty fields, and unidirectional tract estimates 

assert my_dwi.estimate_unidirectional_tracts( verbose=True, clobber=True, debug=True )
```
These unidirectional estimates are used to generate bidirectional ones, using a union operation:

```python
# Generate bidirectional tract estimates 

assert my_dwi.estimate_bidirectional_tracts( verbose=True, clobber=True )
```
The output of these functions is written to the "polylines", "gaussians", and "final" subfolders.

### 5. Pass/Fail Graph

This [optional] command creates a Pajek-format graph with edge weights 0 for failed tracts and 1 for successful ones:

```python
# Create a pass/fail Pajek graph

assert my_dwi.tracts_to_pajek( verbose=True, clobber=True )
```

### 6. Average Streamline Orientation

This step computes the "average" orientation, across subjects, of streamlines traversing a tract. This step is critical for the subsequent estimate of tract-specific anisotropy (TSA). It uses the inverse warp field and linear transforms from the proprocessing steps, to warp streamline orientation vectors from native to ICBM152 space, where they can be averaged.

```python
# Compute voxel-wise average streamline orientations for each tract

assert my_dwi.compute_average_orientations( verbose=True, clobber=True )
```
The output of this function is written to the "avrdir" subfolder.

### 7. Tract-Specific Anisotropy (TSA)

Finally, TSA values can be estimated by regressing the diffusion evidence for each subject against the average streamline orientations computed in the previous step. This yields subject-wise TSA estimates.

```python
# Compute tract-specific anisotropy

assert my_dwi.compute_tsa( verbose=True, clobber=True )
```
The output of this function is written to the "regress_dwi" subfolder, individually for each subject.

### 8. Mean TSA

This [optional] step averages TSA across subjects and produces a mean TSA image, in ICBM152 space.

```python
# Generate average TSA images for each tract

assert my_dwi.generate_mean_tsa_images( verbose=True )
```
The output of this function is written to the "tsa_avr" subfolder.

### 9. TSA Histograms

Finally, TSA histogram plots, for three different tract thresholds, can be generated using the following set of commands:

```python
# Plot TSA histograms
params_plot = {}
params_plot['axis_font'] = 18
params_plot['ticklabel_font'] = 12
params_plot['title_font'] = 18
params_plot['show_labels'] = False
params_plot['show_title'] = False
params_plot['dimensions_tracts'] = (50,40)
params_plot['dimensions_all'] = (50,40)
params_plot['dpi_tracts'] = 150
params_plot['dpi_all'] = 300
params_plot['num_bins'] = 20
params_plot['kde'] = True
params_plot['stat'] = 'density'
params_plot['xlim'] = [-0.25, 0.75]
params_plot['xticks'] = [-0.25, 0.0, 0.25, 0.50, 0.75]
params_plot['color'] = '#2b3ad1'  # blue

tract_names = None

for threshold in [0.1,0.3,0.5]:
    stats = plot.plot_tsa_histograms( params_plot, my_dwi, tract_names=tract_names, threshold=threshold, \
                                      verbose=True, clobber=True )

    # Save TSA stats to CSV file
    stats.to_csv('{0}/stats_tsa_{1:02d}.csv'.format(my_dwi.tracts_dir, round(threshold*100)))
```

## Statistical Analysis

As for tract determination, statistical analysis steps are performed in the Python environment. They are available as a [Jupyter Notebook](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/what_is_jupyter.html) called [GLM Analysis.ipynb](https://github.com/neurocoglab/dwi-tracts/blob/master/GLM%20Analysis.ipynb), that can be edited and executed in a browser window. These steps can also be run from a Python console, or embedded in a script.

The steps, which must be run sequentially, are elaborated below:

### 1. Initialization

The GLM steps require all three sets of parameters: `preproc`, `tracts`, and `glm`. These should be loaded and placed in a single Python dict. 

The code below will instantiate a [DwiTractsGlm](https://github.com/neurocoglab/dwi-tracts/blob/master/dwitracts/glm.py) object and initialize it. Most issues with the configuration will be caught at this step.

```python
# Imports
import json
from dwitracts.glm import DwiTractsGlm
import dwitracts.plot as dwiplot

# GLM Analysis using DwiTractsGlm class

config_file = 'project_full/config_glm_dmn.json'

with open(config_file, 'r') as myfile:
    params = json.loads(myfile.read())
    
params_gen = params['general']
params_glm = params['glm']

with open(params_gen['tracts_config_file'], 'r') as myfile:
    json_string=myfile.read()
    
params['tracts'] = json.loads(json_string)

with open(params_gen['preproc_config_file'], 'r') as myfile:
    json_string=myfile.read()
    
params['preproc'] = json.loads(json_string)

my_glm = DwiTractsGlm( params )

# Initialize the object with the current parameters
assert my_glm.initialize( )
```

### 2. Fit GLMs

GLMs are specified in the configuration file ([see](https://github.com/neurocoglab/dwi-tracts/wiki/GLM-Configuration-File)), and take the following form:

<pre><code>
glm_name
 ├── factors         
 │    ├── {factor_1}  
 │    ├── {factor_2}
 │    ├── {factor_1*factor_2}
 │    ├── ...
 │  
 ├── categorical
 │    ├── {true|<b>false</b>}
 │    ├── {<b>true</b>|false}
 │    ├── {true|<b>false</b>}
 │    ├── ...
 |
 ├── levels
 │    ├── factor_2
 |    │    ├── {level_1}: {integer}
 |    │    ├── {level_2}: {integer}
 │    |    ├── ...
 |    |
 │    ├── ...
 |
 ├── intercept: {true|false}
 └── outlier_z: {threshold}
</pre></code>

Factors define the model to be analyzed, which (for the example above) will be in the form:

<img src="https://github.com/neurocoglab/dwi-tracts/blob/master/docs/wiki/resources/glm_equation.png" height="30px">

...where **Y** are TSA values, **X** are factors, and **β** are the coefficients to be fit.

Factor names correspond to column headers in the CSV table specified by `glm.general.covariates_file`. This file must also contain a column called "Subject" (capitalized), containing participant IDs that match those for the preprocessed images. Interactions can be included by multiplying two columns and naming the new column with the factor names delimited by an asterisk (e.g., "factor_1*factor_2").

Categorical variables must be comprised of integers, where each integer maps to a string (e.g., male=1, female=2). To define a variable as categorical, set it to true in the `categorical` subset. Then add this variable to `levels` and define all levels of the variable as a string/integer pair.

For each GLM, `intercept` defines whether an intercept will be included in the analysis, and `outlier_z` defines the absolute z-value threshold beyond which data points are treated as outliers (and effectively removed from the analysis). Set this to a very high number to prevent outlier removal.

GLMs will be run independently for all voxels where p(tract) > `glm.general.tract_threshold`.

The following step will run each specified GLM in sequence, creating a subdirectory for each as `glm.general.glm_output_dir`/{glm_name} where the results will be stored: 

```python
# Fit all specified GLMs and save results to target directory
assert my_glm.fit_glms( clobber=True, verbose=True )
```

### 3. Extract distance traces

This step extracts traces for each tract, using its "core" polyline (where vertices are at discrete distances along the tract). T-statistics are summarised across voxels at each discrete distance according to the `glm.general.summary_metric` parameter (one of "max", "mean", or "median"), and projected onto the polyline vertices. The "max" metric is recommended. This determines the voxel with the maximal **t'** value after weighting by distance to the core polyline and projects its original **t** value, as explained in the [original article](http://dx.doi.org/10.1038/s42003-022-03073-w). This step produces uncorrected t-statistic projections and their corresponding p-values, along with false-discovery-rate- (FDR-) corrected p-values defined by `glm.general.fdr_method` and `glm.general.fdr_alpha`.

```python
# Extract distance traces from the GLM results
assert my_glm.extract_distance_traces( clobber=True, verbose=True )
```

### 4. Random-field theory correction 

It is also possible (and recommended) to use one-dimensional random field theory (1D-RFT) to apply cluster correction to the t-statistics produced in the previous step. The following step performs this correction:

```python
# Extract distance traces from the GLM results, using RFT1D cluster inference
assert my_glm.extract_distance_traces_rft1d( clobber=True, verbose=True, debug=True )
```

### 5. Plot t-statistic traces

Once t-statistics have been produced, they can be plotted as lines to get an idea of what they look like. The code below will plot a series of lines for uncorrected and corrected t-statistics projected onto the tract traces for each ROI pair:

```python
# Plot t-value distance traces

# Font sizes
params['axis_font'] = 24
params['yticklabel_font'] = 16
params['xticklabel_font'] = 20
params['title_font'] = 40
params['font_scale'] = 1.5
params['image_format'] = 'svg'
params['alpha'] = 0.05
params['write_data'] = True

tract_names = my_glm.tract_names.copy()
tract_names.sort()

# Uncorrected
params['stat_type'] = 'uncorrected'
dwiplot.plot_distance_traces( params, tract_names )

# RFT corrected
params['stat_type'] = 'rft'
dwiplot.plot_distance_traces( params, tract_names )

```

Setting `params.image_format` to a recognized extension (typically: png, pdf, ps, eps, and svg) will produce an image file storing these plots.

The output from this step will look something like this:

![Image showing distance trace lines figure](https://github.com/neurocoglab/dwi-tracts/blob/master/docs/wiki/resources/traces_dmn.png)

For scale, the spacing between lines is **t=1**.

### 7. Generate scatter and violin plots

Once the above steps have been completed, you can plot the results as scatterplots (for continuous variables) and violin plots (for categorical variables). Scatterplots include regression lines and associated confidence intervals, and can also show interactions for categorical variables with two levels.

Plots will be produced for each tract with a significant effect. Data for these plots are generated by:

1. Determining significant trace clusters for positive and negative effects separately.
2. Summarizing the voxel-wise TSA values for each subject, and each tract, for the distances included in these clusters. The summary metric is the same as for distance trace extraction, defined by `glm.general.summary_metric`; one of "max", "mean", or "median". The "max" metric is recommended and included a weighting by distance to the core line, as described in the original article.
3. Producing one or two plots for positive and/or negative effects.

The follow code will generate these plots:

```python
# Plot scatterplots & violin plots for GLM results

# Specify GLM
glm = 'glm-age-sex'

# Set up parameters
params_plot = {}
params_plot['glm'] = glm
params_plot['alpha'] = 0.05
params_plot['outlier_z'] = params_glm[glm]['outlier_z']
params_plot['stat_type'] = 'rft'
params_plot['axis_font'] = 40
params_plot['marker_size'] = 15
params_plot['line_width'] = 4
params_plot['ticklabel_font'] = 33
params_plot['title_font'] = 45
params_plot['legend_font'] = 40
params_plot['legend_scale'] = 3
params_plot['show_title'] = True
params_plot['show_legend'] = True
params_plot['dimensions'] = (12,10)
params_plot['font_scale'] = 0.6
params_plot['write_csv'] = False
params_plot['image_format'] = 'svg'
params_plot['write_data'] = True

# Loop through tracts and call plot function for each
dwiplot.plot_glm_results_all( params_plot, my_glm, verbose=True )
```

Setting `params_plot.image_format` to a recognized extension (typically: png, pdf, ps, eps, and svg) will produced an image file storing these plots.

Setting `params_plot.write_data` will write the plot data as CSV files to a subdirectory called "data".

The resulting figures will look something like this:

![Example scatter and violin plot figure](https://github.com/neurocoglab/dwi-tracts/blob/master/docs/wiki/resources/scatter_violin_example.png)

### 7. Generate aggregrate tract images

An optional step is to produce an image file aggregating across all tracts in a dataset. To do this, use the following command:

```python
# Aggregate tracts into single volumes
assert my_glm.aggregate_tracts(prefix='tract_final_norm_bidir', op='max', verbose=True)
```

The arguments to this function are:

```python
# Aggregate all tracts and save result as single image file
# 
# prefix:     Prefix of the final tract file
# op:         Aggregation to perform (one of "sum" or "max")
# threshold:  Threshold to apply to tract probability (default=0)
# intersects: Path to image file specifying a mask; only tracts that intersect this mask
#              will be included in the aggregate image. Can be None. (default=None)
# verbose:    Whether to print progress to screen
#
def aggregate_tracts( self, prefix, suffix='', op='max', threshold=0, intersects=None, verbose=False ):
```

Notably, to aggregate only tracts that intersect a specified mask volume, the corresponding NIFTI should be specified as a path using the "intersects" argument. This mask file must be in the same space as the tract images (i.e., have 1-to-1 voxel correspondence).

For example, to aggregate only tracts traversing the corpus callosum:

```python
# Aggregate tracts crossing corpus callosum
cc_img = '/path/to/corpus_callosum_mask.nii'
assert my_glm.aggregate_tracts(prefix='tract_final_norm_bidir', suffix='_cc', intersects=cc_img, \
                                op='max', threshold=0, verbose=True)
```

### 8. Generate aggregrate statistics images

Similarly, aggregate images can be generated from the tract-wise statistical images.

```python
# Aggregate stats into single volumes

assert my_glm.aggregate_stats( op='max', pthres=0.05, suffix='-rft', verbose=True, clobber=True )
```

The arguments to this function are:
```python
# Aggregate stats voxelwise across tracts for all GLMs & factors and save to image files
#
# op:          The aggregation to perform; one of "max" or "mean"
# pthres:      The p-value threshold to apply (default=0.05)
# suffix:      Suffix indicating the statistical approach used to obtain the t-statistics
#               (default = '-rft')
# intersects:  Path to image file specifying a mask; only tracts that intersect this mask
#               will be included in the aggregate image. Can be None. (default=None)
# verbose:     Whether to print progress to screen
#
def aggregate_stats( self, op='max', pthres=0.05, suffix='-rft', intersects=None, verbose=False, clobber=False ):
```

### 9. Generate Pajek graphs