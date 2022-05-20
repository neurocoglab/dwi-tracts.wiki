The parameters for preprocessing steps are detailed below. These must be specified as a JSON file; see [this example](https://github.com/neurocoglab/dwi-tracts/blob/master/project/config_preprocess.json). Hierarchy is indicated by dot notation.

Refer to [this webpage](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT) for a detailed explanation of FSL's FDT tools, including BedpostX and ProbtrackX.

## general

| Parameter | Applies To | Description | Default Value |
| --- | --- | --- | --- |
|`fsl_bin` | FSL calls | Location of the binary executables for the FSL installation; leave unset to default to system path |  |
|`root_dir` | Various | Path to the root directory for this project; input and output will be contained here |  |
|`raw_dir` | _Unused_ | Path to original data | original |
|`deriv_dir` | Various | Path to derived data directory, relative to `root_dir`; this will be the output folder for the preprocessing steps | derived/dwi |
|`convert_dir` | Various | Path to NIFTI-format data, relative to `root_dir`; this will be the directory containing your input data | converted/dwi |
|`dir_format` | Various | Indicates whether data are organized subject > modality (subject_first) or modality > subject (modality_first) | subject_first |
|`flags_dir` | Various | Path where completion flag files are to be written, relative to `root_dir` | flags |
|`prefix` | Input | Prefix string (can be empty) to prepend to subject IDs when determining paths to data |  |
|`session` | Various | Session identifier string (can be empty); if defined, an extra session folder will be added to input/output paths |  |
|`subjects_file` | Input | Path (absolute or relative to current directory) to the list of subjects to be processed. This can be all subjects in the input directory, or a subset of them | project/subjects.list |
|`clobber` | Output | Whether to overwrite existing output or skip processing for files that have already been generated | false |
|`dryrun` | Output | If true, processing step will proceed without actually producing output. Useful to validate configuration | false |
|`verbose` | Various | If true, prints lots of messages to the console; if false, processing steps will proceed silently | true|
|`temp_dir` | Output | Where to write temporary data files, for steps that require this | /tmp/ |

## bedpostx

| Parameter | Applies To | Description | Default Value |
| --- | --- | --- | --- |
|`dwi_suffix` | Various | Suffix for file names related to DWI data | _dwi |
|`anat_suffix` | - | Suffix for file names related to anatomical T1w data | _T1w |
|`bval_suffix` | dtifit, bedpostx | Suffix for b-values file | bval |
|`bvec_suffix` | dtifit, bedpostx | Suffix for b-vectors file | bvec |
|`eddy_suffix` | eddy_correct | Suffix for eddy corrected image  | eddy |
|`eddy_reference` | eddy_correct | Volume number for the reference volume that will be used as a target to register all other volumes to | 0 |
|`bet_suffix` | bet | Suffix for brain-extracted image | bet |
|`mni_suffix` | flirt/fnirt | Suffix for images in MNI/ICMB152 transform | space-MNI152lin |
|`mni_ref` | flirt/fnirt | Pattern to identify MNI/ICBM152 reference image | MNI152_${T1}_2mm |
|`mean3g_ref` | flirt/fnirt | Mean FA template image, in MNI/ICBM152 space (contained in the "utils" folder)  | Mean3G.nii.gz |
|`mean3g_mask` | flirt/fnirt | Brain mask for the FA template image, in MNI/ICBM152 space (contained in the "utils" folder) | Mask.nii.gz |
|`mean3g_config` | flirt/fnirt | Configuration file for normalization from MNI/ICBM152 to native diffusion space (contained in the "utils" folder) | G3_FAnormalization.cnf |

## probtrackx

| Parameter | Applies To | Description | Default Value |
| --- | --- | --- | --- |
|`roi_dir` | probtrackx2 | Directory containing ROI mask files in NIFTI format |  |
|`roi_list` | probtrackx2 | File listing or ROIs to process, as a text file with one name per line (no paths or extensions). Path must be absolute or relative to the current directory. ROI files must be contained in `roi_dir` |  |
|`network_name` | probtrackx2 | Name for this set of ROIs |  |
|`distthresh` | probtrackx2 | Probtrackx parameter: defines a lower threshold on total streamline length (mm) | 5.0 |
|`sampvox` | probtrackx2 | Probtrackx parameter: samples random points within a sphere with radius x mm from the center of the seed voxels | 2 |
|`nsteps` | probtrackx2 | Probtrackx parameter: defines the number of steps per streamline | 2000 |
|`cthr` | probtrackx2 | Probtrackx parameter: defines the curvature threshold | 0.2 |
|`steplength` | probtrackx2 | Probtrackx parameter: defines the step length for streamline generation (mm) | 0.5 |
|`nsamples` | probtrackx2 | Probtrackx parameter: defines the number of streamlines to generate per seed voxel | 8000 |
|`fibthresh` | probtrackx2 | Probtrackx parameter: determines the volume fraction before subsidary (i.e., crossing) fibre orientations are considered | 0.01 |

## scheduler
  
| Parameter | Applies To | Description | Default Value |
| --- | --- | --- | --- |
|`submit` | scheduler | Whether to submit bedpostx and probtrackx calls as parallel jobs on a scheduler or run them in series | true |
|`command` | scheduler | Shell command to submit jobs to the scheduler (this will depend on the specific scheduler you have running) | sbatch |
