reorganizeSEM_cleanerversion:

Preprocess the image, which can transfer SEM data to TEM format
1. Download the image locally
2. Use the code ‘reorganizeSEM_cleanerversion.m’

This is a brief guide on how to process raw SEM images using the reorganizeSEM_cleanerversion.m script. This script is designed to filter out noise and artifacts from the images and organize them into a folder structure suitable for the dataset. Here are the steps to follow:

1. Locate the folder that contains the raw SEM images. Make sure that the images are in .tif format and have a consistent naming convention.
2. Copy the reorganizeSEM_cleanerversion.m script into the same folder as the raw images. Open MATLAB and navigate to the folder in the current directory.
3. Run the script by typing reorganizeSEM_cleanerversion.m in the command window and pressing enter. The script will prompt you to enter some parameters, such as the number of rows and columns of the images, the pixel size, and the magnification level. Enter the values as instructed and press enter after each input.
4. The script will then process each image and invert it if necessary. If you do not want to invert the images, you can turn off this option by setting the variable invert to 0 at the beginning of the script.
5. The script will create a new folder called filtered inside the raw image folder. Inside this folder, there will be another folder called 0, which contains all the processed images in .png format.
6. To sync the folder 0 with the dataset folder, open a terminal window and navigate to the filtered folder. Then type rsync -avz 0/ /path/to/dataset/folder/ and press enter. This will copy all the files from folder 0 to the dataset folder, preserving their names and attributes.

log_file_timestamps.m:

This Matlab code extracts timestamps from a log file and calculates the duration of time covered by those timestamps. The log file can contain arbitrary text, but the code expects timestamps to be in the format of "mm/dd/yyyy - hh:mm:ss AM/PM". The code outputs the start and end times, and the duration of time covered by the timestamps in seconds.

[tifTileCoordinateCalculator.m](https://github.com/Songyang-W/SEM_related/blob/main/tifTileCoordinateCalculator.m)
the code is for trakEM function in ImageJ
