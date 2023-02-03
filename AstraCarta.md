## Overview
Provides query access to the Gaia Data Release 3 Archive (GaiaDR3), for downloading catalogue regions given an RA, DEC, and field scale and size, etc. Used by WCSAutoSolver.

##Usage Example

#Code Example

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

## Constructors



## Properties