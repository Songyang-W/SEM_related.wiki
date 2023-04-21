# Select First Two Columns

This is a Python script that reads a list of filenames and selects the first two columns of each row. The script then outputs a new text file with the selected filenames.

## Usage

To use this script, you will need to have Python 3 installed on your machine. You can download the latest version of Python from the official website: https://www.python.org/downloads/

1. Download the script: `select_first_two_columns.py`
2. Open a terminal window
3. Navigate to the directory where the script is saved
4. Run the script with the following command:

    ```
    python select_first_two_columns.py <input_file>
    ```

    Replace `<input_file>` with the name of your input file.

    For example:

    ```
    python select_first_two_columns.py raw_images.lst
    ```

5. The script will generate a new text file with the selected filenames in the same directory as the input file. The output file will have the same name as the input file, with `_output` appended to the end.

    For example:

    ```
    raw_images_output.txt
    ```

## License

This script is released under the MIT License. You can find the full license text in the `LICENSE` file.
