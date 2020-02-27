The Brain Imaging Data Structure ([BIDS](https://bids.neuroimaging.io/)) is a standard developed to make storing, working with, and sharing fMRI data as easy as possible. In a BIDS dataset, every dataset is organized with subjects at the top level. For a full write up of the BIDS standard see the [docs](https://bids-specification.readthedocs.io).

- The top-level directory of the dataset contains the following files:
    - `README.md` - General information about the dataset. Who collected the data? Where was it collected? What are the conditions for re-use?
    - `dataset_description.json` - A JSON file containing additional information including the version of BIDS that was used to organize the data, acknowledgements, funding sources, etc.
    - `participants.tsv` - A tab separated data file containing one line per participant. This should at least contain each participant's age and sex, and can optionally contain any other participant-level information you want to store (scale means, analysis groups...)
- A collection of subject folders (denoted by `sub-` and followed by a unique identifier of least two digits). 
 
Within each `sub-` folder are folders for each of the imaging modalities taken during the experiment (`anat` (anatomical), `func` (functional), `dwi` (diffusion-weighted images), etc.)
- Each modality folder contains the scans from that modality in `.nii` format, along with a `.json` file for each scan containing the scanning parameters. 
- If the scan is a functional scan, there will also be an `..._events.tsv` file containing the events that took place during the corresponding scan. Please review the [docs](https://bids-specification.readthedocs.io/en/stable/04-modality-specific-files/01-magnetic-resonance-imaging-data.html) for a list of commonly included metadata. 

# Converting to BIDS using `HeuDiConv`
There are a number of tools that can be used to convert a dataset to meet the BIDS specifications. These include [dcm2bids]