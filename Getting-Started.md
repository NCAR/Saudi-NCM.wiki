### Below are some small tutorial examples to get familiar with the system

* Cron
  * crontab -l   : This will list the current crontab; it only works on login5 and only for a specific user (if you are not on login5 use: ssh login5)
  * crontab -e   : This will allow you to add/remover/edit job entries in the crontab
* Code
  * cd /scratch/project/k10082/build_mm_released/wrfv4.2.2/cycle_code
  * ls
  * There should be multiple directories and EXECUTABLE_ARCHIVE is where the compiled code is located
* Logs
  * Logs in GMODJOBS
    * cd /scratch/project/k10082/ncm_ops/GMODJOBS/GWPME/logs
    * cd <-timestamp-> i.e. 2025033106
    * less pre_f.log
    * this is all the output from the pre processing for WRF ungrib, metgrid, wrf_real
  * Logs in cycles/<-timestamp->
    * cd /scratch/project/k10082/ncm_ops/cycles/GWPME/GRM/<-timestamp->/WRF_F
    * less rsl.out.0000
    * This is a detailed log file when WRF is being run
    * each rsl.out.* and rsl.error.* correspond to a different CPU
    * rsl.out.0000 and rsl.error.0000 are the main log files
  * Logs in postprocs
    * cd /scratch/project/k10082/ncm_ops/cycles/GWPME/GRM/postprocs/1
    * less output.log
    * this is the log for postprocessing 
* Cycles
  * Look in a timestamp directory
  * cd /scratch/project/k10082/ncm_ops/cycles/GWPME/GRM/2025033106
  * ls -l
* Cycles/postprocs
  * cd /scratch/project/k10082/ncm_ops/cycles/GWPME/GRM/postprocs
  * ls -l
* Images
  * cd /scratch/project/k10082/ncm_ops/cycles/GWPME/GRM/web
  * ls -l
  * cycles, gifs
  * cd /scratch/project/k10082/ncm_ops/cycles/GWPME/GRM/web/cycles/<-timestamp->/gifs
* Distrib
  * cd /scratch/project/k10082/ncm_ops/distrib/GWPME
  * ls -l
  * grib, mobile_grib, netcdf
* GMODJOBS
  * cd /scratch/project/k10082/ncm_ops/GMODJOBS/GWPME
  * ls -l
  * This holds all the configuration files for running wrf
  * cd scripts
  * This holds the main script for cycling run submitCycleMM.csh, and for cold-start run coldstart.csh
  * cd namelists
  * These are where the wrf namelists are found
* git
  * https://github.com/NCAR/Saudi-NCM
  * the repository location
* datbin
  * cd /project/k10082/ncm_ops/datbin
  * advance_cymdh.pl
  * archive
  * distrib
  * ingest
  * pull_products
  * py4wrf
* DUST model
  * cd /scratch/project/k10082/ncm_ops/Dust_realtime
  * ls -l
  * plots.ECMWF, plots.GFS, WPS00Z, WPS00Z.ECMWF, WPS12Z, WRF00Z, WRF00Z.ECMWF, WRF12Z
  * NOTE: They are the directories for running the dust (WRF-Chem) model driven by the 00Z GFS data, 12Z GFS data and 00Z ECMWF data and for subsetting the dust variables and for creating the dust plots
* web server (will be updated later)
* data server (will be updated later)