## Usage ##

Class for converting 2D image data arrays to bitmaps, including three layer images for color image bitmaps, and single layers as grayscale or artificial color.

## Static Methods ##

`public static unsafe Bitmap ArrayToBmp(double[,] image, int scaling, int colour, bool invert, double[] DImCLim, int WinWidth, int WinHeight, bool invertYaxis)` Convert a single layer 2D image to grayscale bitmap object.
* The image data array

/// 
		/// </summary>
		/// <param name="image">.</param>
		/// <param name="scaling">Data scaling: 0 = linear; 1 = square root; 2 = squared; 3 = log.</param>
		/// <param name="colour">Artificial color mapping: 0 = grayscale; 1 = jet; 2 = winter; 3 = lines (detects contours and edges).</param>
		/// <param name="invert">Invert tone...i.e. black becomes white.</param>
		/// <param name="DImCLim">The image contrast limits. A 2-element array which clips the low (element 1) and high (element 2) values when forming the bitmap.</param>
		/// <param name="WinWidth">If it is a small image required, the function will bin if necessary. If no binning desired then set to Int32.Maxvalue.</param>
		/// <param name="WinHeight">If it is a small image required, the function will bin if necessary. If no binning desired then set to Int32.Maxvalue.</param>
		/// <param name="invertYaxis">Flip the image vertically...i.e. about the central horizontal axis.</param>
		