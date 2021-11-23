Use FITSImageSet for loading, manipulating, managing, and writing sets of FITSImage images.

`FITSImageSet();` Constructor for the FITSImageSet class.

`bool Load(array<String^>^ files, array<int>^ range, bool do_stats, bool do_parallel, bool show_waitbar, String^ waitbar_message);` Loads FITS objects into the FITSImageSet. If the FITSImageSet already has members (not previously cleared), then the new members are added (appended) to this FITSImageSet. `files` The full path list of files to load into the set. `range` Range is ZERO based 1-D int array [xmin xmax ymin ymax].  Pass nullptr or Range[0] = -1 to default to full image size. `do_stats` Determine stats for each FITS object when loaded. `do_parallel` Load the FITS files in parallel. `show_waitbar` Optionally show a cancellable waitbar when loading. If cancelled, return value is false. `waitbar_message` Message to display on Waitbar progress if it is shown.

`bool Write(TypeCode precision, bool do_parallel, bool show_waitbar, String^ waitbar_message);` Write the FITSImage objects from the FITSImageSet to disk. `precision` The precision at which to write the image data. `do_parallel` Write the images with parallelism. In the past with platter drives this would have been impossible, but fast solid state drives can handle it. If there's only a few images then don't bother, but useful when writing ~> hundreds.

`void Add(FITSImage^ FITS);` Appends a FITSImage object to the ArrayList FITSImageSet object.

`void AddAt(int index, FITSImage^ FITS);` 

`void RemoveAt(int index);` 

`void RemoveFrom(int index);` 

`void RemoveRange(int index, int count);` 
 
`String^ GetCommonDirectory();` Gets the common directory of the FITSImage objects in the FITSImageSet based on their file paths.

`int Sort(String^ key);` Sort sorts the FITSImageSet list given the key. Returns -1 if there was an error with the sort. `key` If key is "filename" then the FITSImageSet list is sorted according to the member file names. For example if the file names are alphabetical or numeric then the FITSImageSet list will be sorted by increasing file name. Otherwise key is a primary header key and then their corresponding values will be used to sort the FITSImageSet list.

`static FITSImage^ Mean(JPFITS::FITSImageSet^ ImageSet, bool Do_Stats, bool Show_Waitbar);` Create a FITSImage object with primary image that is the pixel-wise mean of the FITSImageSet primary images. `ImageSet` The FITSImageSet object. `Do_Stats` Optionally perform the statistics to determine min, max, mean, median, and stdv of the FITSImage result - saves time if you don't need those. `Show_Waitbar` Optionally compute the function with a cancellable Waitbar. If cancelled, return value is nullptr.

`static FITSImage^ MeanClipped(JPFITS::FITSImageSet^ ImageSet, bool Do_Stats, double sigma);` >Create a FITSImage object with primary image that is the pixel-wise sigma-clipped mean of the FITSImageSet primary images. `sigma` The maximum standard deviation allowed for each pixel column; values beyond sigma are clipped and replaced with the median of the pixel column.

`static FITSImage^ Median(JPFITS::FITSImageSet^ ImageSet, bool Do_Stats, bool Show_Waitbar, String^ waitbar_message);`

`static FITSImage^ Sum(JPFITS::FITSImageSet^ ImageSet, bool Do_Stats, bool Show_Waitbar);`

`static FITSImage^ Max(JPFITS::FITSImageSet^ ImageSet, bool Do_Stats, bool Show_Waitbar);`

`static FITSImage^ Min(JPFITS::FITSImageSet^ ImageSet, bool Do_Stats, bool Show_Waitbar);`

`static FITSImage^ Stdv(JPFITS::FITSImageSet^ ImageSet, bool Do_Stats, bool Show_Waitbar);`

`static void Register(JPFITS::FITSImageSet^ ImageSet, int RefImgIndex, bool Do_Stats);` Auto-register non-rotational primary images from the FITSImageSet. Only works when there is no field rotation in the image set, only translational shifts, and the shifts are less than half of the field. `RefImgIndex` The index in the FitSet list of the reference image to register all the other images to.

`static void GatherHeaders(JPFITS::FITSImageSet^ FITS_Set, FITSImage^ FITS_destination);` Scans all primary FITS headers in the FITSImageSet for identical lines and copies such lines to the specified FITSImage destination primary header. Usage is that perhaps you form the mean of the FITSImageSet as a new FITSImage, and this new FITSImage should contain all the primary header lines which are identical in the FITSImageSet. The existing primary header of the FITS_destination is cleared before the operation, except for essential keywords.
