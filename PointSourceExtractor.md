## Overview

PointSourceExtractor provides functionality for identifying and characterizing point sources in an image. The source extraction algorithm is described here:

https://iopscience.iop.org/article/10.1088/1538-3873/ab7ee8

## Constructors

`public PointSourceExtractor()` The default constructor for the class object, used when an image is to be examined for sources.

`public PointSourceExtractor(double[] XCoords, double[] YCoords)` The constructor for the class object used when an image already has a given list of coordinate locations for sources in the image. Use overload of `Extract_Sources` to determine source characteristics at the coordinate locations.

`public PointSourceExtractor(JPFITS.FITSBinTable BinTablePSE)` The constructor for the class object based on a PointSourceExtractor saved from another session.