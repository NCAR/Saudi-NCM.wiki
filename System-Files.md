The WRF model system files are the scripts and executables that support the model. Data ingest scripts, postprocessing scripts, data push scripts and others. These should be owned by a single individual.

/lustre/project/k1206/system_TEMPLATE has all of these files  
Directories include

* bin
  * Files for a custom ImageMagick install
  * sshpass - allows ftp access to NCM observation computer with a stored password
  * snuff - a script that kills processes
  * scrub - a script that helps scrub old files
* cron
  * crontab.now - this is the operational crontab on shaheen log in nodes
  * crontab.dm - this is the special crontab on shaheen:dm2 which pushes the very large netcdf and grib files to a machine at NCEP
* datlog
  * diretory that contains all the logs from data ingest
* distrib
  * push2game.sh - pushes the large files to an NCM machine
  * push2webserver.sh - pushes images to the web server
* datbin
  * archive
    * old directory from saudi-c3 that archives observations - not in use
    * advance_cymdh.pl - a perl script for date functions
    * py4wrf
      * Files to create meteograms and timeseries
    * distrib
      * a copy of distrib above
    * ingest
      * curl_madis.pl - downloads madis data
      * downloadGFS.py - downloads GFS data
      * ecmwfp - ftp password for getting ecmwf data
      * getecmwf - script to grab ecmwf files from NCM computer
      * get_pmeobs.pl - script to grab pme obs from NCM computer
      * get_sst083.csh - script to download SST files - **not in use because the data is in the GFS files**
      * wget_satRadiance.pl - script to download satellite radiance files - current not in use
