In the job definition directory there are a bunch of configuration files  
The current job definition directory is /lustre/project/k1206/x_fisherh/GMODJOBS/GWPME  

* flexinput.job.pl
  * NUM_DOMS = 3   change this value to run a different number of domains
  * FCST_LENGTH = 72   change this value to run a different number of forecast hours
* flexinput_config.pl
  * DATA_ICBC_DIR = $DATADIR."/gfs4"   change this if you want to use gfs5 or gfs3
  * $ICBC_NAME_TEMPLATE = "CCYYMMDDHH_fh.FFFF_tl.press_gr.0p5deg.grib2"   if you change the above parameter you will need to make sure your file pattern matches the new data

* namelists
  * wrf.nl.template
    * use this to change physics, domain sizes, other parameters
  * wps.nl.template
    * if your domain size has change you need to edit this file, otherwise it can stay the same even if you change physics

* wps
  * This contains the geo_em file or geography files. These are static and don't need to change unless you change your domain sizes.