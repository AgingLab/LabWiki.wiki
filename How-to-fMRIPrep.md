# How to fMRIPrep

Hi Superlab\!  
This is a quick guide on how to run fMRIprep either at the CIC or any Digital Research Alliance (aka Compute Canada) cluster. It includes a bunch on information about the software, the requirements, how to run it, and an example at the end.

[What is fMRIPrep?](#what-is-fmriprep)  
[What do I need to run it?](#what-do-i-need-to-run-it)  
[How to run fMRIPrep?](#how-to-run-fmriprep)  
[Other recommendations/considerations](#other-recommendations-considerations)  
[Example](#example)

<a id="what-is-fmriprep"></a>
## What is fMRIPrep?

First things first, what is fMRIprep, and why would we use it? (This includes a lot of copy-paste from [fMRIPrep’s website](https://fmriprep.org/en/stable/)).  
> “*fMRIPrep* is a functional magnetic resonance imaging (fMRI) data preprocessing pipeline that is designed to provide an easily accessible, state-of-the-art interface that is robust to variations in scan acquisition protocols and that requires minimal user input, while providing easily interpretable and comprehensive error and output reporting. It performs basic processing steps (coregistration, normalization, unwarping, noise component extraction, segmentation, skull-stripping, etc.) providing outputs that can be easily submitted to a variety of group level analyses, including task-based or resting-state fMRI, graph theory measures, and surface or volume-based statistics. (...) *fMRIPrep* performs minimal preprocessing. Here we define ‘minimal preprocessing’ as motion correction, field unwarping, normalization, bias field correction, and brain extraction."

The *fMRIPrep* pipeline uses a combination of tools from well-known software packages, including [FSL](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/), [ANTs](https://stnava.github.io/ANTs/), [FreeSurfer](https://surfer.nmr.mgh.harvard.edu/) and [AFNI](https://afni.nimh.nih.gov/). This pipeline was designed to provide the best software implementation for each state of preprocessing, and will be updated as newer and better neuroimaging software become available.

This tool allows you to easily do the following:

* Take fMRI data from raw to fully preprocessed form.  
* Implement tools from different software packages.  
* Achieve optimal data processing quality by using the best tools available.  
* Generate preprocessing quality reports, with which the user can easily identify outliers.  
* Receive verbose output concerning the stage of preprocessing for each subject, including meaningful errors.  
* Automate and parallelize processing steps, which provides a significant speed-up from manual processing or shell-scripted pipelines.”

So briefly, the pipeline automates the processing of fMRI data, utilizing and “packing” tools from various neuroimage processing software.  

The software has the capability of running FreeSurfer (`reconall`) along the way, and use those outputs for registration and for projecting functional data into the cortical surface. For now, we have not implemented that in the lab.

<a id="what-do-i-need-to-run-it"></a>
## What do I need to run it?

- **An fMRIPrep singularity image:** fMRIPrep can be [downloaded](https://fmriprep.org/en/stable/installation.html) as a python code (which is complicated and not recommended if you are not looking to intervene the code), or as a singularity image (since Docker can’t be used either in the clusters nor the CIC). To create the image, follow the steps [here](https://www.nipreps.org/apps/singularity/) (\*), and you can check all of the potential versions you might want to use [here](https://hub.docker.com/r/nipreps/fmriprep/tags)  
  - \* tldr;
  ```bash
    
    $ singularity build /my_images/fmriprep-<version>.simg \
                        docker://nipreps/fmriprep:<version>  
    ```
    Some of the clusters (and the CIC) have some fMRIPrep versions as modules, however, getting your own image will give you controll over which version you want to run.
- **A dataset in BIDS format:** this is the main input. For the software to work, the raw data must be organized following the [BIDS specification](https://bids-specification.readthedocs.io/en/stable/). Briefly, this means that all the information from each participant must be contained in a single directory, and inside it, the data needs to be ordered first by session and then by imaging modality, following specific naming conventions. Neuroimaging data must be in [nifti data format](https://nifti.nimh.nih.gov/), and for each `*nii.gz` file, there must be an accompanying `json` fille. If your data is in `minc` format, you can use `mnc2dcm` from `minctoolkit`, but remember to create the json file too (although we don’t really have fMRI data in minc). If your data is still in `DICOM` format, you can use the `dcm2niix` tool (also installed as a module at the CIC and the clusters), which will convert the format and create the `json`. Keep in mind that the all the images must be raw (*i.e.*, without any type of processing).  
  - Make sure to have a `dataset_description.json` file in your data folder, else, fMRIPrep won’t run.  
- **A FreeSurfer licence:** this is needed regardless of whether you're going to run FreeSurfer or not, because the regular fMRIPrep uses some FreeSurfer tools. You can get your licence [here](https://surfer.nmr.mgh.harvard.edu/registration.html) and you’ll get a `txt` file that you need to put in a location where your code can find it.  
- [**Templateflow**](https://www.templateflow.org/) **(if you are running on a cluster)\*:**  “*TemplateFlow* is a modular, version-controlled resource that allows researchers to use templates "off-the-shelf" and share new ones.”. fMRIPrep uses this resource to resample its outputs to common spaces (for example, to resample to MNI). By default, it tries to access the web to download the data, however, this tends to break the processes when working on the Digital Alliance’s clusters. The solution I’ve found for these cases is to get the data, transfer it to the cluster where you want to run fMRIPrep, and then indicate in the code where to find it (more on this later).

## Outputs

The main outputs are:

- Preprocessed data (aka. “derivatives”):  very self descriptive. There are three types of derivatives: anatomical, functional, and FreeSurfer (if it was run). The anatomical outputs are “not the best” (i.e. for any *structural* analysis, it’s better to use ~~other pipelines~~ PELICAN), but are necessary for registering the functional data to the structural one and further to be able to resample the outputs to any available template.  
- Confounds: besides the images themselves, their descriptors and transforms, a tsv file is generated with a series of confounds. This is very relevant to any further analysis.  
- HTML for QC: the pipeline creates a series of images for quality controlling the output, and then creates an html file with those, some descriptions, references, citations, and also indicates if the process was successful or if it broke (and the error).

<a id="how-to-run-fmriprep"></a>
## How to run fMRIPrep?

Overall, running fMRIPrep follows a simple formula:
	`fmriprep data/bids_root/ out/ participant -w work/`  
How to call fMRIPrep will vary according to the installation method, which means that in most cases, we’ll have to call it through Singularity (in which case some elements must be bound before calling the image). After declaring the input, output, participant, and work directory, you can add different arguments to modify the run’s parameters.  
[Here](https://fmriprep.org/en/stable/usage.html) is a list of all the arguments that can be used.


<a id="other-recommendations-considerations"></a>
## Other recommendations/considerations

### Temporary files
 During fMRIPrep’s process, it creates A LOT of temporary files, stored in the “work” directory. Those are useful in some cases, for example, if the process breaks, it can start “from where it stopped”, instead of doing it from scratch. Also, it is possible to re-run changing some parameters, but “using the same base”. However, keeping all of those files can be costly in terms of space and number of files (which is important to consider when using computing clusters). It might be advisable to delete these files at the end of the run.

 ### Saving
 Besides the many temporary files that are created, in general the output of a fMRIPrep run contains several files, which can eventually become problematic in clusters due to the quotas. It is a good idea to compress and save all of the output in a single file. Some tools that can be used for this are [squashfs](https://tldp.org/HOWTO/SquashFS-HOWTO/whatis.html) and [dwarfs](https://github.com/mhx/dwarfs).

### About BIDS
fMRIPrep's default behavior is to run a "bids validation", escentially checking that the dataset complies with the BIDS requirements. The validation can be turned off with the `--skip-bids-validation` flag, which usually simplifies the process. However, if you are facing troubles running the pipeline and can't understand why, running a BIDS validation might be very usefull. This validation can be done _"outside"_ fMRIPrep (with [these tools](https://bids.neuroimaging.io/tools/validator.html)), and doing it that way have some advantages. For instance, using the command line version or running it as a singularity image, allows you to save the output to a file or skip the warnings and only report errors, among others ([here](https://bids-validator.readthedocs.io/en/latest/user_guide/command-line.html) are the list of options). When working in a computing cluster, the easiest way to go is with a singularity image (which can be built the same way as the fMRIPrep image), although some modifications might be needed. Here is a working example that uses the `verbose` option to get a list of all the files with errors (identifying the error for each one), skips the warnings, and creates a `txt` file with the output:

```bash
module load apptainer

singularity exec \
	-B <path_to_data>:/data:ro \
	bids_validator.simg \
	deno run \
		--allow-read \
		--allow-write \
		--allow-env \
		/src/bids-validator.js /data -v -o <output_file>.txt --ignoreWarnings

```
Finally, [this is a guide](https://bids-validator.readthedocs.io/en/latest/user_guide/issues.html) to understand the validator's output. 

## Example
This is an example of a succesfull run in the Nibi cluster. 
```bash
#!/bin/bash

module load apptainer

### Define paths ###

proj_path=<your_project_directory> #Base directory

input=${proj_path}/data/<input_name> #Reference to where the input is
output=${proj_path}/outputs/<output_name>
output_fmriprep=${output}/fmriprep #Where will the output will be stored



if [ ! -d "$output_fmriprep/logs" ];
then
	mkdir -p $output_fmriprep/logs
fi



SUBJECT=$1 #passing the variable from a wrap call
# SUBJECT=<x>

echo "Running for participant ${SUBJECT}"

echo "--------------------------------------------------------------------------"

export APPTAINERENV\_TEMPLATEFLOW\_HOME=${proj\_path}/templateflow
export APPTAINER\_BINDPATH=$APPTAINERENV\_TEMPLATEFLOW\_HOME
export APPTAINER\_BIND=${proj\_path},${input},${output\_fmriprep},${output\_fmriprep}/logs,$APPTAINERENV\_TEMPLATEFLOW\_HOME

singularity run --cleanenv -B ${proj\_path}:/scratch -B $APPTAINERENV\_TEMPLATEFLOW\_HOME ${proj\_path}/fmriprep-24.1.1.simg \\

${input} ${output\_fmriprep} participant \	 
	--participant-label ${SUBJECT} \	
	--skip\_bids\_validation \	
	--nthreads 16 \	
	--omp-nthreads 16 \	
	--low-mem \
	--longitudinal \	
	--output-spaces anat MNI152NLin2009cAsym:res-2 \	
	--fs-license-file ${proj\_path}/fs\_license.txt \	
	--fs-no-reconall \	
	--output-layout bids \	
	--work-dir ${output\_fmriprep}

```
