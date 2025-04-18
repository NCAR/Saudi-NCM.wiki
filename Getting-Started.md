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
    * cd /lustre/project/k1206/x_fisherh/GMODJOBS/GWPME/logs
    * cd <-timestamp-> i.e. 2022011500
    * less pre_f.log
    * this is all the output from the pre processing for WRF ungrib, metgrid, wrf_real
  * Logs in cycles/<-timestamp->
    * cd /scratch/x_fisherh/cycles/GWPME/GRM/<-timestamp->/WRF_F
    * less rsl.out.0000
    * This is a detailed log file when WRF is being run
    * each rsl.out.* and rsl.error.* correspond to a different CPU
    * rsl.out.0000 and rsl.error.0000 are the main log files
  * Logs in datlog
    * curl_madis.cron_output
    * cycles_distrib.log
    * dust_plots00Z.log
    * dust_plots0Z.log
    * dust_plots12Z.log
    * get_ecmwf.log
    * get_gfs4.py_output
    * get_pmeobs.log
    * get_sst083.cron_output
    * grib_distrib.log
    * grib_web_distrib.log
    * images_web_distrib.log
    * netcdf_distrib.log
    * rsync2gamep.log
    * wget_satRadiance.log
  * Logs in postprocs
    * cd /scratch/x_fisherh/cycles/GWPME/GRM/postprocs/1
    * less output.log
    * this is the log for postprocessing 
* Cycles
  * Look in a timestamp directory
  * cd /scratch/x_fisherh/cycles/GWPME/GRM/2022011512
  * ls -l
* Cycles/postprocs
  * cd /scratch/x_fisherh/cycles/GWPME/GRM/postprocs
  * ls -l
* Distrib
  * cd /lustre/project/k1206/x_fisherh/distrib
  * ls -l
  * cycles, gifs, grib, mobile_grib, netcdf, DUST_plots
* GMODJOBS
  * cd /lustre/project/k1206/x_fisherh/GMODJOBS/GWPME
  * ls -l
  * This holds all the configuration files for running wrf
  * cd namelists
  * these are where the wrf namelists are found
* git
  * https://github.com/NCAR/Saudi-NCM
  * the repository location
* datbin
  * cd /lustre/project/k1206/x_fisherh/datbin
  * advance_cymdh.pl
  * archive
  * ingest
  * params
  * scrub_files
* DUST model
  * cd /lustre/project/k1206/Dust_realtime
  * ls 
  * cd WRF00Z
  * ls -l
  * NOTE: This is the running directory for the dust model: Nothing in the directory should be changed.
* web server?
* data server?