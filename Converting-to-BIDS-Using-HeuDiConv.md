The Brain Imaging Data Structure ([BIDS](https://bids.neuroimaging.io/)) is a standard developed to make storing, working with, and sharing fMRI data as easy as possible. For a full write up of the BIDS standard see the [docs](https://bids-specification.readthedocs.io).

- The top-level directory of the dataset contains the following files:
    - `README.md` - General information about the dataset. Who collected the data? Where was it collected? What are the conditions for re-use?
    - `dataset_description.json` - A JSON file containing additional information including the version of BIDS that was used to organize the data, acknowledgments, funding sources, etc.
    - `participants.tsv` - A tab-separated data file containing one line per participant. This should at least contain each participant's age and sex, and can optionally contain any other participant-level information you want to store (scale means, analysis groups...)
- A collection of subject folders (denoted by `sub-` and followed by a unique identifier of least two digits).

Within each `sub-` folder are folders for each of the imaging modalities taken during the experiment (`anat` (anatomical), `func` (functional), `dwi` (diffusion-weighted images), etc.)
- Each modality folder contains the scans from that modality in `.nii` format, along with a `.json` file for each scan containing the scanning parameters.
- If the scan is a functional scan, there will also be an `..._events.tsv` file containing the events that took place during the corresponding scan. Please review the [docs](https://bids-specification.readthedocs.io/en/stable/04-modality-specific-files/01-magnetic-resonance-imaging-data.html) for a list of commonly included metadata.

# Converting to BIDS using HeuDiConv
There are a number of tools that can be used to convert a dataset to meet the BIDS specifications. These include [dcm2bids](https://github.com/cbedetti/Dcm2Bids), [bidskit](https://github.com/jmtyszka/bidskit), and [bidsify](https://github.com/NILAB-UvA/bidsify). My personal favorite is the Heuristic DICOM Converter [HeuDiConv](https://github.com/nipy/heudiconv).

HeuDiConv converts from DICOM to `.nii` format, and reorganizes the dataset to meet BIDS specifications in the process. HeuDiConv uses a program called [dcm2niix](https://github.com/rordenlab/dcm2niix) to do the actual conversion from DICOM to `.nii`, and uses a `heuristic.py` file as a script to correctly generate and sort files into folders based on certain parameters. HeuDiConv reads these parameters from the metadata header of the DICOM files.

For an excellent tutorial overview of HeuDiConv, you can check out [this page](http://reproducibility.stanford.edu/bids-tutorial-series-part-2a/)

To convert from DICOM to BIDS-formatted `.nii` files, we are going to complete the following steps:
- Download and install heudiconv and dcm2niix along with their dependencies
- Ensure that DICOMS are correctly organized for heudiconv
- Conduct a dry-run of heudiconv to get the DICOM header info that is needed to create the `heuristic.py` file.
- Write the initial draft of the `heuristic.py` file
- Test the heuristic on a small subset of the participants and check for errors.
- Validate BIDS compliance
- Correct any necessary errors and re-run across the whole dataset.
- Conduct some manual clean-up.

## Downloading and installing heudiconv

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

For now, we will just worry about the `-d`, `-s`, and `-c`, `-f`, and `-o` flags. These enable you to tell heudiconv:
- Where your DICOM directory is (`-d`)
- What your list of subjects is (`-s`)
- What you should use to convert (`-c`)
- Where your `heuristic.py` file is (`-f`). For now, we will just use the default `convertall` heuristic.
- Where you want heudiconv to put your converted files (`-o`).

We will also pass it the `--overwrite` flag so it won't throw an error if the directory isn't empty.

Your command will look something like this:

```
heudiconv -d DICOMDIR/sub-{subject}/* -s 01 02 03 -c none -f convertall -o heudiconv_temp --overwrite
```

When you run this command, it should create a hidden folder in heudiconv_temp called `.heudiconv`. This directory contains the `dicominfo.tsv` file that you will need to create your heuristic file. This file should contain information abut the total number of DICOM files, the series id, the TR, TE, sequence name, and other information. Before you move on to the next step, be sure that you have run heudiconv across your whole dataset and checked the `dicominfo.tsv` files to make sure that there is nothing screwy (runs that are too long, missing runs, etc).

## Writing the heuristic
Now that we have completed our test run, we can start to construct the heuristic that will be used to sort the files correctly. This heuristic will be a python file that creates a dictionary from the `seqinfo` contained in the `dicominfo.tsv` files for each subject, and then uses this dictionary to sort and name the files appropriately. I've placed an example heuristic file in the repo and titled it `example_heuristic.py`. You can open this in your favorite text editor and take a look.

This file has two main functions `create_key()` which creates formatting strings for each type of scan, and `infotodict()` which reads the `seqinfo` from the `dicominfo.tsv` and performs some checks to sort the files appropriately.

For each type of scan. you are going to have an entry that looks like this:

```
[scan_type] = create_key('sub-{subject}/[modality]/sub-{subject}_[desired filename]{item:01d}_[scan_type]')
```

Where `scan_type`, `desired filename` and `modality` should be entered manually. The `subject` and `item:01d` fields will be filled in automatically using [f-strings](https://realpython.com/python-f-strings/). This is what determines how your files will be sorted.

You will also have a dictionary called `info` that you fill with each of your `scan_type` keys, and a set of conditions that determine what `scan_type` each scan in your protocol matches with. These conditions are tested using a for loop.

Let's show an example:

```
for idx, s in enumerate(seqinfo):
      if (s.dim1 == 320) and (s.dim2 == 320) and ('t1_fl2d_tra' in s.protocol_name):
          info[t1w].append(s.series_id)
```

In this example, a scan would be assigned the `t1w` scan type if it contained "320" in both the `dim1` and `dim2` columns of the `seqinfo.tsv`, and contained "t1_fl2d_tra" in the `protocol_name` column. You will have one "if" statement for each scan type that you have.

Once you finish all of the "if" statements, you can save your `heuristic.py` file and move on to the next step.

## Test the heuristic and check for errors
Once you've created your heuristic, you are ready to run heudiconv again, but this time you are actually going to convert the files. Your command is going to look something like this:

```
heudiconv -d DICOMDIR/sub-{subject}/* -s 01 02 03 -c dcm2niix -f heuristic.py -o heudiconv_temp -b --overwrite
```

Notice that we've changed the `-c` flag to `dcm2niix`, and we've changed the `-f` flag to `heuristic.py`. If you've run this command with no errors, check your output directory to make sure that it's arranged correctly. We are also adding the `-b` flag which tells heudiconv to generate the other files (JSONs and TSVs) that we will need for BIDS-compliance.  

After you've run the command (pending it's correctly), check your output folder to make sure that your files look like they are in the correct place and that they have the name that you want. If the dataset looks good, we are ready to validate it using the BIDS compliance checker.

## Validating the test dataset

1. From a terminal run `pip install bids_validator` to acquire the [BIDS Validator PyPi package](https://pypi.org/project/bids-validator/).
2. Open a Python interactive session by typing `python` into your terminal.
3. Import the BIDS Validator package by typing `from bids_validator import BIDSValidator`
4. Check if the directory is BIDS compatible by entering the command:

```
BIDSValidator().is_bids('path/to/bids/directory')
```

Hopefully it works! If not, take a look at the errors and troubleshoot.

## Running heudiconv across the whole dataset

Now that we have a mini-dataset that is BIDS-compatible, we will need to run the whole script across all of our subjects. Luckily we can do this rather simply by rerunning command re ran earlier and pass it our whole list of subjects.

```
heudiconv -d DICOMDIR/sub-{subject}/* -s 01 02 03 [...] -c dcm2niix -f heuristic.py -o bids_nii -b --overwrite
```

We will also tell it to put the output in a new folder called `bids_nii`.

## Manual clean-up
There may be a little bit of manual clean up that you want to do, probably just putting some information in the `participants.tsv` file and the `README.md` file. Once this is done, you have a BIDS formatted dataset that can be passed on to the next step -- `fMRIPrep`
