# Introduction
I have the most experience creating the fsca input data. Leanne has a login to download modscag-historic data from the JPL Snow Team. The fsca files are saved on snowserver in hydroData/WestUS_Data/MODSCAG. The scripts in this repo assume you are using these files from JPL, but stored on snowserver.

You should check out the [MODSCAG](https://snow.jpl.nasa.gov/portal/data/help_modscag) page from the NASA JPL Snow Team to learn more about the data and the possible values.

all scripts referenced in this file are stored in the `prepare_fsca` directory the snodis repo

# Outcome
To complete the setup for the fsca related files you will have a directory structure like this:

`input_fsca`
  - UpperColoradoRiver
    - 2000
      - 2000.dat
      - dateselect.txt

# Details
## Prepare fsca input data

The script `reproj_resamp_snowserver.sh` is a commandline shell script that will mosaic and reproject the sinusoidal modscag images to a geographic projection system for the domain your specify. The script uses some basic bash commands to retrieve the files for each date and uses [gdalwarp](http://www.gdal.org/gdalwarp.html) to produce geotif files for your domain.

Once you have a folder of geotif files, you will need to convert the data to the GrADS format and create a fsca.dat file for each year. You can use [tif2dat.m](../blob/master/prepare_fsca/tif2dat.m) matlab script in snodis/prepare_fsca. The .dat file will contain an image for each day of the year starting January 1. Don't forget about leap years. Name this .dat file with the year, eg 2000.dat, and place it in `input_fsca/UpperColoradoRiver/2000`. Naturally the file for each year will have its own name and be in its own folder.

**NB**: Personally I think it would be better to directly download the modscag files from JPL each time rather than relying on the snowserver archive, or have some version control instituted. I've processed the snowserver modscag data only to learn that the JPL Snow Team updated MODSCAG but didn't tell us.

## Quality Control of the fsca Images

It is expected that you visually filter the fsca images. The problem is that the cloud mask is unreliable. The JPL Snow Team have spent some time to develop their own cloudmask but I've still found obvious issues where you might not want to use the data. The script `eval_fsca.R` lets you visually compare the modscag, mod10a1 (the official NASA fscsa product), and mo09ga products side by side (see product details below). You can select which image you like best (if any) and it will save the date to a text file. You will use this text file to tell snodis which fsca images it should read and interpolate between. Yes this process takes a while and the r script is not particularly fast.

This is obviously a very subjective decision. Maybe someone will create a reliable cloud mask one day. Some of the things that I considered:

- do the modscag and mod10a1 cloudmasks agree?
- do you see edge effects of the cloudmask? i.e. are there areas of snow with a "cloud" border around them? these are probably wet snow at lower elevations that are being falsely being classified as clouds. I found the modscag cloud mask particularly susceptible to this after ~May.
- think about the shape of the mountain range and where there is consistently snow. clouds tend to present themselves in circular clumps rather than as a spine-like shape.
- are there irregular clouds on one side of the image or the other? does this coincide with the sensor zenith angle >30°? I used 30° as the cutoff for a poor sensor zenith angle. This corresponds to the upper 2 terciles specified by Jeff Dozier in his cloud mask splining [paper](http://www.sciencedirect.com/science/article/pii/S0309170808001437).
- cloud commission may be better than cloud omission. if part of the domain looks very clear but the other part is clouded, I usually accepted the image knowing that we would interpolate fsca in the clouded pixels. Sometimes I found the modscag mask to omit clouds but mod10a1 would classify too many clouds. I decided it was better to be safe with the mod10a1 mask.
- are you "desperate" for an image? if it's been a while since you've had an acceptable image you might decide to keep a so-so image. Since you are looking at the images sequentially, you might get a so-so image that you decide to keep for this reason and then next a super clear image. Every year that I evaluated I would go back and manually add/delete dates from the text file if this scenario happened.

### modscag

You will have already created modscag geotifs above.

### mod10a1

At the time I was doing the processing, collection 5 was available. Collection 6 has since been released with a temperature mask removed and supposedly it's a better cloud mask in the spring (which is when these cloud masks often have problems). `get_mod10a1.sh` can be used to download the .hdf mod10a1 files from NASA with wget from an ftp server. The [earthdata](https://search.earthdata.nasa.gov) portal can also be used to subset and download the data. You will need to mosaic and reproject this data to the same grid as modscag. You can use [mod10a1fsca2geotif.sh](../blob/master/prepare_fsca/mod10a1fsca2geotif.sh) to prepare the geotif files using bash and gdal. It looks like Leanne has some scripts on snowserver that use arcpy.

### mod09ga

This is the surface reflectance product from modis. Because the modscag algorithm becomes less certain has the satellite deviates from nadir I used the zenith angle for each date to help decide if I wanted to record the date of an image.  The [earthdata](https://search.earthdata.nasa.gov) portal can also be used to subset and download the data. You will need to mosaic and reproject this data to the same grid as modscag. I can't seem to find the script to do this with gdal, but it should be relatively straightforward to modify mod10a1fsca2geotif.sh.

TODO: Track down script to extract sensor zenith angle, mosaic and reproject. Theo?

### dateselect text file

After you finish your quality control screening, you will have a text file with dates of good images. This text file should be renamed dateselect.txt and placed alongside the .dat file of fsca data. VERY IMPORTANT: snodis only estimates SWE from Mar 1 to Aug 1 so delete any dates outdie this range.
