# MATLAB Code: Mosaic Log Information Extraction

This MATLAB code is designed to extract information from mosaic log files. It processes a folder containing log files with specific file names and extracts the date and time information from each file, as well as the desired data from the 6th line of each file. It then converts the extracted information into the desired format and stores the results in a two-column output.

## Getting Started

To use this code, follow these steps:

1. Clone the repository or download the source code files.

2. Make sure you have MATLAB installed on your system.

3. Open MATLAB and set the current directory to the location where the code files are saved.

4. Modify the `folderPath` variable in the MATLAB script to specify the folder path where your mosaic log files are located.

5. Run the MATLAB script.

6. The output will be displayed as a table in the MATLAB command window.

## Requirements

- MATLAB (Version R2016b or later)

## File Structure

The repository contains the following files:

- `extractMosaicInfo.m`: The main MATLAB script that performs the extraction of information from mosaic log files.

## Usage Example

```matlab
% Set the folder path where the files are located
folderPath = '/path/to/folder/';

% Rest of the code...

% Sample output:
%   Column1               Column2
% __________________    ___________
% 'Region8_1845222777'    '230301184754'
% 'Region8_1845222777'    '230301184754'
% ...

