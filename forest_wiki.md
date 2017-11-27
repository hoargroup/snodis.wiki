# Introduction
The two forest canopy density products I used are detailed below. I did not see a large difference in SWE between the two but this should be more thoroughly evaluated. Given the large amount of forest mortality in the western United States I wanted to provide a quasi-dynamic forest cover.

# Outcome
input_static
  - UpperColoradoRiver
    - forden\*.dat

You will need to specify the filename for the forest canopy density in the main*.pro before running the model. Don't forget you will also have dem.dat and dem4nldas.dat alongside the forden\*.dat file.

# Details
## NLCD
The simplest is to download the forest canopy density from the USGS National Land Cover Database ([NLCD](https://www.mrlc.gov/nlcd2011.php)) and use a single canopy density product for all years of your simulation. Aggregate and reproject this 30m product to your modscag grid and convert to a binary .dat file. See [tif2dat.m](../blob/master/prepare_fsca/tif2dat.m) for guidance to create the .dat file.

## Hansen forest change
Another option is to use a time-varying forest canopy product. This is tricky because it doesn't really exist as far as I know. Most products simply quantify forest loss. I created my own using Google Earth Engine and v1 of the University of Maryland Global Forest Cover Change product ([Hanson et al. 2013](http://science.sciencemag.org/content/342/6160/850.full?ijkey=qi7xw32vGj1mc&keytype=ref&siteid=sci))

Yearly forest canopy files were created on google earth engine using the UMD global forest cover change [product](https://earthenginepartners.appspot.com/science-2013-global-forest). Processing was done at native 30m resolution and output to modis resolution with average resampling. Unfortunately google changed their API a bit so [this script](https://code.earthengine.google.com/cdef840536300ebf699e1a93f55ff8e8) does not run anymore. If you update the functions you could use the latest UMD forest change product to update the canopy density through the current year. I've also placed a copy at [snodis/master/prepare_forest/umd_eescript.js](../blob/master/prepare_forest/umd_eescript.js)

In summary, forest cover was determined from landsat images for 2000.  A classification algorithm is run to detect change on a pixel by pixel basis. Products available from Hansen et al. are 2000 forest cover (30 m), a 'gain' image from 2000-2012, a loss image 2000-2012, and an image that contains the year of most significant loss. There is no information about how much loss or gain occurred, simply if and in the case of loss when.

The yearly images here were processed with some assumptions that I came up with after talking to [Sarah Hart](https://labs.wsu.edu/hart/):
1. pixels with gain were increased by 5% each year
2. pixels with loss were decreased to 25% of the previous year's canopy (year of loss is known)
3. pixels with gain and loss have the 5% gain only up to the year of loss.
4. pixels with gain and loss have no growth after loss.

I never got around to testing these thresholds, in part because the USGS had not released tree canopy products for 2001, 2006, and 2011 that were derived with the same methodology. The reprocessing of the 2001 and 2006 tree canopy products with the 2011 algorithm seems to have been completed now. One idea I had was to start with the 2000 forest cover and then optimize the growth/loss percentages based on the values in the NLCD forest density products from 2001, 2006, and 2011.

My yearly files are hosted in my [Google Drive](https://drive.google.com/drive/folders/0B-5Tfl3L8LCiRzFvUVlTSXBjbVE?usp=sharing)
