The parameters for preprocessing steps are detailed below. These must be specified as a JSON file; see [this example](https://github.com/neurocoglab/dwi-tracts/blob/master/project/config_preprocess.json). Hierarchy is indicated by dot notation.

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
|`prefix` | Various | Prefix string (can be empty) to prepend to subject IDs when determining paths to data |  |
|`session` | Various | Session identifier string (can be empty); if defined, an extra session folder will be added to input/output paths |  |
|`subjects_file` | .. | .. |  |
|`clobber` | .. | .. | false |
|`dryrun` | .. | .. | false |
|`verbose` | .. | .. | true|
|`temp_dir` | .. | .. | /tmp/ |

## bedpostx

| Parameter | Applies To | Description | Default Value |
| --- | --- | --- | --- |
|`dwi_suffix` | .. | .. | _dwi |
|`anat_suffix` | .. | .. | _T1w |
|`bval_suffix` | .. | .. | bval |
|`bvec_suffix` | .. | .. | bvec |
|`eddy_suffix` | .. | .. | eddy |
|`eddy_reference` | .. | .. | 0 |
|`bet_suffix` | .. | .. | bet |
|`mni_suffix` | .. | .. | space-MNI152lin |
|`mni_ref` | .. | .. | MNI152_${T1}_2mm |
|`mean3g_ref` | .. | .. | Mean3G.nii.gz |
|`mean3g_mask` | .. | .. | Mask.nii.gz |
|`mean3g_config` | .. | .. | G3_FAnormalization.cnf |
|`job_script` | .. | .. | bedpostx_job.sh |

## probtrackx

| Parameter | Applies To | Description | Default Value |
| --- | --- | --- | --- |
|`roi_dir` | .. | .. |  |
|`roi_list` | .. | .. |  |
|`network_name` | .. | .. |  |
|`distthresh` | .. | .. | 5.0 |
|`sampvox` | .. | .. | 2 |
|`nsteps` | .. | .. | 2000 |
|`cthr` | .. | .. | 0.2 |
|`steplength` | .. | .. | 0.5 |
|`nsamples` | .. | .. | 8000 |
|`fibthresh` | .. | .. | 0.01 |
|`job_script` | .. | .. | probtrackx_job.sh |

## scheduler
  
| Parameter | Applies To | Description | Default Value |
| --- | --- | --- | --- |
|`submit` | .. | .. | true |
|`command` | .. | .. | sbatch |
