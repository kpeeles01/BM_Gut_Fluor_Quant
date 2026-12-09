# Drosophila Gut Basement Membrane Fluorescence Analysis

An automated pipeline that measures basement membrane fluorescence in *Drosophila* gut images. A Jupyter Notebook runs the images through a series of ilastik modules and produces one spreadsheet per fluorescence channel, plus matching background spreadsheets.

## Contents

This repository has two versions of the workflow. Use the one that matches the number of channels in your images:

| Workflow | Channels |
|---|---|
| **3-channel** | Muscle, fluorescence, DAPI |
| **4-channel** | Muscle, fluorescence 1 (red), fluorescence 2 (green), DAPI |

Each workflow folder contains:
- The Jupyter Notebook that runs the analysis
- The four ilastik modules the notebook uses

## Requirements

**Software**
- [Jupyter Notebook](https://jupyter.org/install), or another program that can run `.ipynb` files
- [ilastik](https://www.ilastik.org/download) Tested on ilastik-1.4.1b20

**Python packages**

The notebook needs the following packages. To install them, run:

```
pip install numpy h5py opencv-python pillow matplotlib pandas jupyterlab-h5web openpyxl
```

If you use Anaconda, `numpy`, `h5py`, `pillow`, `matplotlib`, and `pandas` are already installed.

## Image requirements

- **Channel count:** The number of channels in your images must match the workflow you use (3 or 4).
- **Channel order:** Muscle must be in channel 0, and the muscle staining must be clear.
- **Processed images:** Images must be processed (for example, not Apotome raw files).
- **Sum intensity projections (SumIPs):** Multi-slice images must be converted to a SumIP before analysis.
- **Consistent slice number:** Every image analyzed together must have the same number of slices. For example, don't compare a 20-slice SumIP with a 30-slice SumIP, because a sum projection's intensity depends on the number of slices.
  - *Example settings:* 20–30 slices at optimal slice thickness, 40x oil objective.
- **One folder:** Put all SumIP `.tif` files you want to analyze in a single folder.

## How to run

1. Install the software and Python packages listed under [Requirements](#requirements).
2. Download the workflow folder that matches your images (3-channel or 4-channel).
3. Open the notebook and edit **cell 2** so it contains the location of ilastik on your computer and of each ilastik module. Save the notebook. You only need to do this once.
4. Click **Run All Cells**.
5. When prompted, select the folder that contains your SumIP images. No further input is needed until the analysis finishes.

## What the pipeline does

1. **Organizes files.** Creates the subfolders it needs inside your selected folder and moves the SumIP images into a subfolder called `SumIP`.
2. **Segments the muscle.** The `Muscle_Segmentation` ilastik module identifies muscle pixels and outputs a segmentation.
3. **Builds the basement membrane map.** The muscle segmentation is dilated outward by 3 pixels, and the original segmentation is subtracted. The remaining outline is the `BM_Map`.
4. **Measures basement membrane fluorescence.** The `Spreadsheets` ilastik module lays the `BM_Map` over the original SumIP and outputs one spreadsheet of measurements per image.
5. **Finds the background.** The `Bkgd_pt1` ilastik module predicts the background regions outside the gut.
6. **Measures the background.** The `Bkgd_pt2` ilastik module lays the background prediction over the original SumIP and outputs one spreadsheet of measurements per image.
7. **Combines the results.** For each image, the total fluorescence across all regions is divided by the total area, giving one value per image.

## Output

- One spreadsheet of fluorescence values per fluorescence channel into the 'Spreadsheets' subfolder
- One spreadsheet of background values per fluorescence channel into the 'Background' subfolder

## After the analysis

1. Subtract each channel's background values from its fluorescence values.
2. Apply the normalization and statistical tests your experiment needs.
