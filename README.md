# Code for the Hyperspectral Dataset of Paintings

Python code and notebooks for working with the [Hyperspectral Dataset of Paintings](10.5281/zenodo.24164442): preprocessing raw FX10/FX17/IQ data into ready-to-use reflectance cubes, and widgets for inspecting the cubes.


## Structure

```
.
├── environment.yml
├── LICENSE
├── README.md
├── data/                           # place data here
└── code/
    ├── cube_tools.py               # widgets: CubeClipper, BandSurfer, SpectralExplorer
    ├── stitching_functions.py      # strip alignment and stitching (FX10, FX17)
    ├── resize.py                   # resizing to the physical painting dimensions
    ├── stitching.ipynb             # example: stitching FX10/FX17 strips
    ├── resizing.ipynb              # example: resizing the stitched images
    ├── cube_tools_example.ipynb    # example: cube inspection widgets
    └── pigments.ipynb              # paint reference spectra: inspection and extraction
```

## Getting started

### 1. Environment

```bash
conda env create -f environment.yml
conda activate paintings-env
```


### 2. Data

Download the dataset from Zenodo (10.5281/zenodo.24164442) and place it in a `data/` folder, keeping its folder layout (see the accompanying README.md file for dataset). 

## Preprocessing

For all: camera captures dark reference automatically. 
White reference strip is present in the raw data (below the painting), so crop and use that. 
Reflectance is computed as (raw - dark) / (white - dark). 
Then the FX10 and FX17 strips are aligned, stitched, cropped to just the painting and finally resized to match the original dimensions of the painting.

(See the code for more details)


## Widgets

Defined in `cube_tools.py`, with examples in [`code/cube_tools_example.ipynb`](code/cube_tools_example.ipynb).

| Widget | Purpose |
|---|---|
| `CubeClipper` | crop regions of interest from a cube and save them as `.npy` |
| `BandSurfer` | scroll through the bands of a cube |
| `SpectralExplorer` | plot spectra by clicking or lassoing a region |


## License

MIT, see `LICENSE`.
