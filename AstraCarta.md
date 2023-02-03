## Overview
Provides query access to the Gaia Data Release 3 Archive (GaiaDR3), for downloading catalogue regions given an RA, DEC, and field scale and size, etc. Used by WCSAutoSolver.

## Usage Example

### Code

`FITSImage fimg = new FITSImage("C:\\Users\\Joseph E Postma\\Desktop\\median tonny\\MU Cam_513515_West_Clear_60s_-40d.fit", null, true, true, true, true);`

`//you have to know if your RA & DEC keywords are in degree.degree format, or sexagesimal.`<br />
`//AstraCarta needs degree.degree, these images are sexagesimal`<br />
`string sra = fimg.Header.GetKeyValue("RA");`<br />
`string sdec = fimg.Header.GetKeyValue("DEC");`<br />
`WorldCoordinateSolution.SexagesimalElementsToDegreeElements(sra, sdec, "", out double dra, out double ddec);`<br />

`//populate the optional arguments for AstraCarta query`<br />
`ArrayList args = new ArrayList();`<br />
`keys.Add("-fitsout");//need a fits binary table for WCS solver`<br />
`keys.Add("-overwrite");//overwrite existing files instead of appending`<br />
`eys.Add(“-buffer”);//just for demo`<br />
`keys.Add(2);//enlarge the query region by 2 arcminutes around the nominal image field`<br />

`string fullcataloguepath = AstraCarta.Query(dra, ddec, 1.8, fimg.Width, fimg.Height, keys);//calls GaiaDR3 online`<br />
`//keys is optional and can be left out entirely if no options needed`<br />

`MessageBox.Show(fullcataloguepath);`

### User Interface

`JPFITS.AstraCarta ac = new AstraCarta();`<br />
`ac.CloseOnComplete = true;`<br />
`if (ac.ShowDialog() == DialogResult.Cancel)//manually fill entries on the form to get what you want`<br />
`    return;`<br />
`MessageBox.Show(ac.Result_Filename);`<br />

## Constructors

`JPFITS.AstraCarta();//usually used for showing the dialog form`<br />

Construct AstraCarta with some mandatory and optional values. Useful for repeating/specifying user interface option settings.<br />

`JPFITS.AstraCarta(double ra, double dec, double scale, int pixwidth, int pixheight, ArrayList? optArgs = null)`<br />
`ra` The right acension of the field center.<br />
`dec` The declination of the field center.<br />
`scale` The plate scale in arcseconds per pixel.<br />
`pixwidth` The number of horizontal pixels of the image.<br />
`pixheight` The number of vertical pixels of the image<br />
`optArgs` Optional arguments list. Possible arguments can be found here: https://github.com/user29A/AstraCarta/wiki, or with AstraCarta.Help() call.
<br />Be sure to pass the switch "-argument"; for example do not pass "buffer", but pass "-buffer", etc.
<br />Arguments and their values should be consecutive, for example: 
<br />`optArgs.Add("-buffer);`
<br />`optArgs.Add(2);`<br /> and so on.
<br />Boolean arguments do not require a value, and their presence indicates true. For example the presence of <br />`optArgs.Add("-fitsout");`<br /> equates to true for writing the file as a FITS bintable.

## Properties

`public string Result_Filename`

`public bool ExecuteOnShow`

`public bool CloseOnComplete`

## Static Methods

Perform a query with no user interface dialog form. Will throw an informative exception if something goes wrong. Returns a string which is the filename of the catalogue data downloaded. If nothing was found the string will be empty.<br />
`public static string Query(double ra, double dec, double scale, int pixwidth, int pixheight, ArrayList? optArgs = null)`<br />
`ra` The right acension of the field center.<br />
`dec` The declination of the field center.<br />
`scale` The plate scale in arcseconds per pixel.<br />
`pixwidth` The number of horizontal pixels of the image.<br />
`pixheight` The number of vertical pixels of the image<br />
`optArgs` Optional arguments list. Possible arguments can be found here: https://github.com/user29A/AstraCarta/wiki, or with AstraCarta.Help() call.
<br />Be sure to pass the switch "-argument"; for example do not pass "buffer", but pass "-buffer", etc.
<br />Arguments and their values should be consecutive, for example: 
<br />`optArgs.Add("-buffer);`
<br />`optArgs.Add(2);`<br /> and so on.
<br />Boolean arguments do not require a value, and their presence indicates true. For example the presence of <br />`optArgs.Add("-fitsout");`<br /> equates to true for writing the file as a FITS bintable.
