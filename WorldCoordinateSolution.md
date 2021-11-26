## Usage

WorldCoordinateSolution class for creating, interacting with, and solving the paramaters for World Coordinate Solutions for the FITS image standard.

## Constructors

`public WorldCoordinateSolution()` Default constructor.

`public WorldCoordinateSolution(JPFITS.FITSHeader header` Constructor based on an existing FITS image header which contains FITS standard keywords for a WCS solution.

## Properties

`public PointF[] Grid_RightAscensionLabelLocations` Returns an array of PointF locations created within Grid_MakeWCSGrid for printing labels to the window.

`public PointF[] Grid_DeclinationLabelLocations` Returns an array of PointF locations created within Grid_MakeWCSGrid for printing labels to the window.

`public string[] Grid_RightAscensionLabels` Returns an array of Right Ascension sexagesimal values for each grid line from Grid_RightAscensionPoints.

`public string[] Grid_DeclinationLabels` Returns an array of Right Ascension sexagesimal values for each grid line from Grid_RightAscensionPoints.

`public PointF[][] Grid_RightAscensionPoints` Returns an array of arrays of PointF's each of which represent grid lines at intervals of Right Ascension.

`public PointF[][] Grid_DeclinationPoints` Returns an array of arrays of PointF's each of which represent grid lines at intervals of Declination.

`public double[,] CD_Matrix` Gets or Sets the column-major CD matrix for this class instance.

`public double[,] CD_Matrix_Inverse` Gets the inverse of the CD matrix.

`public double WCSFitResidual_MeanPix` Gets the mean of the residuals of the WCS solution in pixel units; should be very small as per least squares minimization.

`public double WCSFitResidual_StdvPix` Gets the standard deviation of the residuals of the WCS solution in pixel units; gives the average WCS solution error in pixels.

`public double WCSFitResidual_MeanSky` Gets the mean of the residuals of the WCS solution in arcseconds; should be very small as per least squares minimization.

`public double WCSFitResidual_StdvSky` Gets the standard deviation of the residuals of the WCS solution in arcseconds; gives the average WCS solution error in arcseconds.

## Members

`public void Grid_Invalidate()` Invalidates the existing grid so that it can be updated for new display settings.

`public double GetCDi_j(int i, int j)` Gets the one-based row-major element from the CD matrix CDi_j[int i, int j], where i is the row index, and j is the column index.

`public void SetCDi_j(int i, int j, double val)` Sets the one-based row-major element from the CD matrix CDi_j[int i, int j], where i is the row index, and j is the column index.

`public double[] GetCVALValues(int coordinate_Axis)` Gets the array of coordinate values on one-based axis i used for this World Coordinate Solution.

`public void SetCVALValues(int coordinate_Axis, double[] cvals)` Sets the array of coordinate values on one-based axis i (Coordinate_Values[i]) used for this World Coordinate Solution.

`public double[] GetCPIXPixels(int coordinate_Axis)` Gets the array of one-based coordinate pixels on one-based axis n (Coordinate_Pixels[n]) used for this World Coordinate Solution.

`public void SetCPIXPixels(int coordinate_Axis, double[] cpixs)` Sets the array of one-based coordinate pixels on one-based axis n (Coordinate_Pixels[n]) used for this World Coordinate Solution.














