Software needed:
- Jupyter Notebook or other software to read .ipynb ( https://jupyter.org/try )
- ilastik ( https://www.ilastik.org/download )
#
#
Included analysis:
- Jupyter Notebook code to run analysis on _Drosophila_ gut basement membrane fluorescence
       - 3 channels ( muscle, fluorescence measuring, DAPI)
       - 4 channels ( muscle, fluorescence 1 (red), fluorescence 2 (green), DAPI)
- ilastik modules that the code uses
#
#
#
Input:
- Folder with SumIP .tif of _Drosophila_ gut surface with muscles clearly stained in channel 0

Output:
- Spreadsheets with fluorescence and background values for each sample
#
#
#
Image specifications for analysis:
- The '3 channel' and '4 channel' sets of analysis can only run images with the appropriate number of channels
- Images need to be processed (ex: not Apotome Raw) and a SumIP if multiple slices
    - the number of slices can vary, I typically use 20-30 slices of optimal width and 40x oil magnitude
    - the number of slices has to be consistent across all images comparing at once; i.e. do not compare fluorescence of a 20 slice SumIP to a 30 slice SumIP
- SumIPs of all images to process should be in one folder
#
#
#
Workflow:
1. Ensure all needed software is on your device.
2. Download desired workflow folder for 3 or 4 channel images.
3. In Jupyter Notebooks, edit cell 2 to contain the path for ilastik on your device and for each of the ilastik modules.
     Once this has been run before locally and saved, this would not need to be redone every time
4. Hit 'Run All Cells' in Jupyter Notebooks.
5. The code will prompt the user to select the folder to be processed.
     No further user input is needed until processing is complete
6. Necessary subfolders will be made within the selected folder and SumIP images moved into one titled 'SumIP'
7. SumIP images are run through the "Muscle_Segmentation" ilastik module that identifies pixels that are 'muscle' and outputs a segmentation
8. The muscle segmentation ouput is dilated out by three pixels and the original segmentation is subtracted, creating a "BM_Map" (basement membrane map)
9. The second ilastik module "Spreadsheets" lays the "BM_Map"  over the original SumIP and outputs spreadsheets for each image with values for the areas in the BM_Map
10. The third ilastik module "Bkgd_pt1" predicts regions of the image outside of the gut that are background.
11. The fourth ilastik module "Bkgd_pt2" lays these predictions over the original SumIP images and outputs spreadsheets for each image with values in that prediction.
12. The spreadsheets for each image are consolidated by getting the total fluorescence value in all regions / total area to get one value per image.
13. The final output is one spreadsheet for each fluorescence channel and one spreadsheet for background of each fluorescence channel.
#
#
#
After analysis:
1. Subtract background from the appropriate fluorescence spreadsheet.
2. Conduct appropriate normalization or statistics on final fluorescence values.
