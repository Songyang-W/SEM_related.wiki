Replace `image_file.png` with the name of your PNG image file containing the barcode. If the image file is in a different directory, provide the full path to the image file.
5. The script will process the image, create a filtered and inverted image, and save it with the filename `<image_file>_filtered_inverted.png` in the same directory as the input image file.
6. The filtered and inverted image will also be displayed for visual inspection.

## How it Works

The `barcode_filter.py` script follows these steps to filter and invert the image:

1. Loads the input PNG image file using OpenCV's `cv2.imread()` function.
2. Converts the image from the BGR color space to the HSB (Hue, Saturation, Brightness) color space using OpenCV's `cv2.cvtColor()` function.
3. Extracts the Hue, Saturation, and Brightness components from the HSB image.
4. Applies thresholding on the Hue, Saturation, and Brightness components using OpenCV's `cv2.inRange()` function to create binary masks.
5. Combines the binary masks to create a final binary mask using OpenCV's `cv2.bitwise_and()` function.
6. Inverts the binary mask by subtracting it from 255 to create an inverted mask.
7. Applies the inverted mask on the input image using OpenCV's `cv2.bitwise_and()` function to create the filtered and inverted image.
8. Saves the filtered and inverted image with a filename appended with `_filtered_inverted.png` using OpenCV's `cv2.imwrite()` function.
9. Displays the filtered and inverted image using OpenCV's `cv2.imshow()` function for visual inspection.
