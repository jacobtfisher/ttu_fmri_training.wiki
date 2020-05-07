`fMRIPrep` is a standardized pipeline for preprocessing fMRI data that is robust to variations in scan acquisition protocols and provides easily interpretable and comprehensive error and output reporting. 

fMRIPrep performs basic processing steps (coregistration, normalization, unwarping, noise component extraction, segmentation, skullstripping etc.) providing outputs that can be easily submitted to a variety of group-level analyses, including task-based or resting-state fMRI, graph theory measures, surface or volume-based statistics, etc. fMRIPrep uses BIDS input and provides BIDS-compatible output. 

For a more comprehensive overview of fMRIPrep, please read the [documentation](https://fmriprep.readthedocs.io/en/stable/) for the package, as well as the associated [manuscript](https://www.nature.com/articles/s41592-018-0235-4). Pay special attention to the [workflows](https://fmriprep.readthedocs.io/en/latest/workflows.html) that fMRIPrep uses during pre-processing. 

In order to run fMRIPrep on the cluster, we will need to use a program called [Singlularity](https://sylabs.io/guides/3.4/user-guide/) that will package all of the items needed for a scientific workflow (software and libraries, data, etc). This will require a couple of extra steps, but it should be relatively straightforward once it's set up. 

## Creating the Singlularity Container
In order to create the singularity container that will run fMRIPrep, we will need to log onto a worker node on the cluster (see instructions [here](https://github.com/jacobtfisher/TTU_fMRI_training/wiki/Connecting-to-a-Jupyter-Notebook-Running-on-the-Cluster#steps-to-connect-to-jupyter-on-a-queue-worker-node)).
 
Once you are logged onto the worker node, enter the following command: 

```
singularity build /my_images/fmriprep-<version>.simg docker://poldracklab/fmriprep:<version>
```

where `<version>` is the version of fMRIPrep that you want to run (typically `latest` is fine).

## Running the Singularity Container

Once the container has been constructed, we will need to run the container using the `singularity run` command from the command line. 

```
$ singularity run --cleanenv fmriprep.simg \
    path/to/data/dir path/to/output/dir \
    participant \
    --participant-label label
```

Here, the `--cleanenv` command ensures that the container initiates its own clean computing environment rather than using variables set on the host machine (e.g. for Python or Python packages). 

## Defining Environment variables

It is possible to define environment variables scoped within the container by using the `SINGULARITYENV_*` command, in combination with `--cleanenv`. For example, we can set the `FreeSurfer` license variable (for more information about the FreeSurfer License see [here](https://fmriprep.readthedocs.io/en/stable/usage.html#fs-license)) as follows:

```
$ export SINGULARITYENV_FS_LICENSE=$HOME/.freesurfer.txt
$ singularity exec --cleanenv fmriprep.simg env | grep FS_LICENSE
```

The first command will add the FreeSurfer license to the singularity environment. The second command will check to make sure the license has been entered correctly. You should get an output something like the following

```
FS_LICENSE=/path/to/freesurfer/license/.freesurfer.txt
```

## Exposing the Data to the Container

In order to get the container to see the data, and any other files that we want to give it, we have to "expose" the directories to the container so that the processes happening in the container can see the data. We do this in the command to run the sigularity container:

```bash
singularity run --cleanenv collab_files/my_images/fmriprep-latest.simg \
    collab_files/bids_nii collab_files/preproc \
    participant \
    --participant-label 01 --nthreads 16 --fs-no-reconall --fd-spike-threshold .5 --use-aroma \ 
    -w collab_files/preproc/fmriprep_work 
``` 

Here, we've specified that the data live in `collab_files/bids_nii`, and that we want the finished results to output to `collab_files/preproc`. 

We also have to set some fmriprep-specific variables after the `participant` flag. These includ:
- `participant_label` - here just `01` since we are only running one subject
- `nthreads` - the number of threads that we want to allocate for this participant. 16 is a good number, but you can go higher to speed it up.
- `fs-no-reconall` - this disables the `reconall` function within `freesurfer`, a submodule within fmriprep. It's cool because it gives you really pretty 3d maps of the cortex. It's not cool because it takes > 24hrs per subject to run. I typically leave it off.
- `fd-spike-threshold` - the threshold at which to let you know that there has been a spike in _framewise displacement_, an indicator of a motion artifact.
- `use-aroma` - Indicates that we should use `AROMA` as our motion correction algorithm. It's the current standard. It takes awhile (~2-3 hrs per subject) but it's good at providing motion confounds. 

Finally, we set the working directory with the `-w` flag. 

In order to run this container on the cluster in parallel, we will need to slightly modify the script, adding the necessary metadata for `SGE` to know what to do. 

```bash
#!/bin/bash
#$ -V
#$ -cwd
#$ -S /bin/bash
#$ -N fmriprep
#$ -o logs/fmriprep/subject_$TASK_ID.out
#$ -e logs/fmriprep/subject_$TASK_ID.out
#$ -m be -M jacob.taylor.fisher@gmail.com
#$ -q omni
#$ -pe mpi 72
#$ -P quanah
#$ -t 1-30

singularity run --cleanenv collab_files/my_images/fmriprep-latest.simg collab_files/bids_nii collab_files/preproc participant --participant-label 01 --nthreads 16 --fs-no-reconall --fd-spike-threshold .5 --use-aroma -w collab_files/preproc/fmriprep_work
```
You can look up the function of each of these flags in the TTU cluster documentation [here](https://www.depts.ttu.edu/hpcc/userguides/general_guides/job_submission.php).

## Checking fMRIPrep Outputs

One of the nicest things about fmriprep is that it gives you a host of information regarding the quality of your MRI data and the preprocessing that was applied. These live in the html files in the fmriprep output folder. In order to view these files in your local browser, you need to start up an http server on the cluster, and then tunnel to the port that is exposed on the server. 

### On the cluster:
1. Navigate to the folder where the fmriprep outputs are stored (`/lustre/scratch/mzielins/collab_files/preproc/fmriprep`)
2. Start an HTTP server by typing `python -m http.server`. This will start a server on port `8000`. 

### On your computer
1. Open a terminal and type `SSH -NL 8000:localhost:8000 {eraider}@quanah.hpcc.ttu.edu`
2. Navigate to your browser and type in `http://localhost:8000`

This should give you a list of files that you can click on. Any of the `sub-{}.html` files should be fine.

## Troubleshooting 

For troubleshooting the process of running fMRIPrep in a singularity container see [this link](https://fmriprep.readthedocs.io/en/stable/singularity.html#troubleshooting)