The Brain Imaging Data Structure ([BIDS](https://bids.neuroimaging.io/)) is a standard developed to make storing, working with, and sharing fMRI data as easy as possible. In a BIDS dataset, every dataset is organized with subjects at the top level. For a full write up of the BIDS standard see the [docs](https://bids-specification.readthedocs.io).

- The top-level directory of the dataset contains the following files:
    - `README.md` - General information about the dataset. Who collected the data? Where was it collected? What are the conditions for re-use?
    - `dataset_description.json` - A JSON file containing additional information including the version of BIDS that was used to organize the data, acknowledgements, funding sources, etc.
    - `participants.tsv` - A tab separated data file containing one line per participant. This should at least contain each participant's age and sex, and can optionally contain any other participant-level information you want to store (scale means, analysis groups...)
- A collection of subject folders (denoted by `sub-` and followed by a unique identifier of least two digits). 
 
Within each `sub-` folder are folders for each of the imaging modalities taken during the experiment (`anat` (anatomical), `func` (functional), `dwi` (diffusion-weighted images), etc.)
- Each modality folder contains the scans from that modality in `.nii` format, along with a `.json` file for each scan containing the scanning parameters. 
- If the scan is a functional scan, there will also be an `..._events.tsv` file containing the events that took place during the corresponding scan. Please review the [docs](https://bids-specification.readthedocs.io/en/stable/04-modality-specific-files/01-magnetic-resonance-imaging-data.html) for a list of commonly included metadata. 

# Converting to BIDS using HeuDiConv
There are a number of tools that can be used to convert a dataset to meet the BIDS specifications. These include [dcm2bids](https://github.com/cbedetti/Dcm2Bids), [bidskit](https://github.com/jmtyszka/bidskit), and [bidsify](https://github.com/NILAB-UvA/bidsify). My personal favorite is the Heuristic DICOM Coverter [HeuDiConv](https://github.com/nipy/heudiconv). 

HeuDiConv converts from DICOM to `.nii` format, and reorganizes the dataset to meet BIDS specifications in the process. HeuDiConv uses a program called [dcm2niix](https://github.com/rordenlab/dcm2niix) to do the actual conversion from DICOM to `.nii`, and uses a `heuristic.py` file as a script to correctly generate and sort files into folders based on certain parameters. HeuDiConv reads these parameters from the metadata header of the DICOM files.

For an excellent tutorial overview of HeuDiConv, you can check out [this page](http://reproducibility.stanford.edu/bids-tutorial-series-part-2a/)

To convert from DICOM to BIDS-formatted `.nii` files, we are going to complete the following steps:
- Download and install heudiconv and dcm2niix along with their dependencies
- Ensure that DICOMS are correctly organized for heudiconv
- Conduct a dry-run of heudiconv to get the DICOM header info that is needed to create the `heuristic.py` file.
- Write the initial draft of the `heuristic.py` file
- Test the heuristic on a small subset of the participants and check for errors. 
- Correct any necessary errors and re-run across the whole dataset. 
- Conduct some manual clean-up. 

## Downloading and installing HeuDiConv

We can install HeuDiConv and dcm2niix using `conda`. To install both in one go, make sure your environment of choice is active and enter the following command:
```
conda install -c conda-forge heudiconv dcm2niix
```
This command goes to a special conda repository called conda-forge and downloads, unpacks, and installs these two packages. 

## Arrange DICOM files for HeuDiConv
In order for HeuDiConv to be able to run on your DICOMS, they need to be arranged by subject, with each folder containing all of the raw DICOMS from the whole scanning session. 

```
DICOMDIR
├── sub-01
│   └── {DICOM FILES}
├── sub-02
│   └── {DICOM FILES}
...
```

This can be easily done using scripting if you'd rather not do it manually, but you could also do it manually and move it to the cluster after it's organized. 

## Conduct a dry-run of HeuDiConv to get DICOM header info
Once your DICOM files are arranged, you can run heudiconv on the dataset to have it read in the DICOM headers that you can use to generate your `heuristic.py` file.

Here are the flags that you can pass to heudiconv. For a description of what each of these options does, you can read the [docs](https://readthedocs.org/projects/heudiconv/downloads/pdf/latest/)

```
usage: heudiconv [-h] [--version]
                 [-d DICOM_DIR_TEMPLATE | --files [FILES [FILES ...]]]
                 [-s [SUBJS [SUBJS ...]]] [-c {dcm2niix,none}] [-o OUTDIR][-l LOCATOR] [-a CONV_OUTDIR] 
                 [--anon-cmd ANON_CMD][-f HEURISTIC] [-p] [-ss SESSION] [-b] 
                 [--overwrite][--datalad] [--dbg]
                 [--command {heuristics,heuristic-info,ls,populate-templates,sanitize-˓→jsons,treat-jsons}]
                 [-g {studyUID,accession_number}] 
                 [--minmeta][--random-seed RANDOM_SEED] 
                 [--dcmconfig DCMCONFIG][-q {SLURM,None}] [--queue-args QUEUE_ARGS]
```

For now, we will just worry about the `-d`, `-s`, and `-c`, `-p`, and `-o` flags. These enable you to tell heudiconv:
- Where your dicom directory is (`-d`)
- What your list of subjects is (`-s`)
- What you should use to convert (`-c`)
- Where your `heuristic.py` file is (`-p`). For now we will just use the default `convertall` heuristic.
- Where you want heudiconv to put your converted files (`-o`). 

We will also pass it the `--overwrite` flag so it won't throw an error if the directory isn't empty.

Your command will look something like this:

```
heudiconv -d DICOMDIR -s 01 02 03 -c none -p convertall -o heudiconv_temp --overwrite
```

When you run this command, it should create a hidden folder in heudiconv_temp called `.heudiconv`. This directory contains the `dicominfo.tsv` file that you will need to create your heuristic file. 