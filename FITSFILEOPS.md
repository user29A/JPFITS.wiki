## Overview 

FITSFILEOPS static class for facilitating interaction with FITS data on disk. Typically a user would never need to use this class, but it is used internally by JPFITS almost everywhere for facilitating the extraction of header and data blocks from FITS files.

## Static Members

`bool SCANPRIMARYUNIT(FileStream fs, bool scanpastprimarydata, ref ArrayList? header_return, ref bool has_extensions)` Scans the primary header unit and data of a FITS file. Returns false if the file is not a FITS file.
* `fs` The FileStream of the FITS file.
* `scanpastprimarydata` True to set the FileStream fs position to the end of the data block, otherwise the fs position will be at the end of the primary header block, i.e. at the beginning of the primary data.
* `header_return` Returns the header of the extension as an ArrayList with each 80-character header line being a String^ member of this list. Pass nullptr if not required.
* `has_extensions` Returns whether or not the FITS file may contain extensions.
		