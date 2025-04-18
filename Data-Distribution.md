### grib and netcdf files: /scratch/project/k10082/ncm_ops/distrib/GWPME
* grib
  * grib contains timestamped directories containing grib files
* mobile_grib
  * mobile_grib contain grib files that only contain a few fields for use in the mobile app
* netcdf
  * netcdf contains timestamped directories containing the netcdf output files

### WRF-RTFDDA images: /scratch/project/k10082/ncm_ops/cycles/GWPME/GRM/web
* cycles
  * cycles contain a list of timestamps containing all of the images for that cycle
* gifs
  * gifs contain directories labeled with an hour time stamp containing the most recent images for that forecast hour

### Dust images: /scratch/project/k10082/ncm_ops/Dust_realtime
* DUST_plots contain a list of timestamps containing the dust plots for that run cycle
* Three kinds of dust plots are created: vertically integrated AOD at 600 nm, vertically integrated dust mass, dust concentration at surface
* /scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z
* ls -l
  * 2025040100.plots   2025040200.plots

* /scratch/project/k10082/ncm_ops/Dust_realtime/WRF12Z
* ls -l
  * 2025040112.plots   2025040212.plots

* /scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z.ECMWF
* ls -l
  * 2025033100.plots   2025040100.plots