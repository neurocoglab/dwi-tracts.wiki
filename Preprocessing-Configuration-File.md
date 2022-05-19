The parameters for preprocessing steps are detailed below. These must be specified as a JSON file; see [this example](https://github.com/neurocoglab/dwi-tracts/blob/master/project/config_preprocess.json). Hierarchy is indicated by dot notation.

## general

| Parameter | Applies To | Description | Default Value |
| --- | --- | --- | --- |
|`fsl_bin` | .. | .. | .. |
|`root_dir` | .. | .. | .. |
|`raw_dir` | .. | .. | original |
|`deriv_dir` | .. | .. | derived/dwi |
|`convert_dir` | .. | .. | converted/dwi |
|`dir_format` | .. | .. | subject_first |
|`flags_dir` | .. | .. | flags |
|`prefix` | .. | .. | .. |
|`session` | .. | .. | .. |
|`subjects_file` | .. | .. | .. |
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
