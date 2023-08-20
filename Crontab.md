[Current crontab 08/20/2023](https://github.com/NCAR/GAMEP/blob/master/home/cron/crontab.now)

The crontab on shaheen only exists on the interactive node cdl2 and should not be installed anywhere else

Crontab time installed on shaheen uses local time (GMT+3) so any model operations needs to be set in UTC.  Therefore, three (3) hours need to be added to crontab configuration (e.g., cycles start at 0 UTC, 6 UTC, 12 UTC, and 18 UTC which will be configured in crontab as 3,9,15,21)

Individual entries
* 30 4,10,16,22 * * * /home/x_fisherh/datbin/ingest/downloadGFS.py 7 gfs4 >& /home/x_fisherh/datlog/get_gfs4.py_output
  * downloads GFS4 (0.5 degree; 0.25 degree GFS products too large to be used with the current bandwidth limitations) 
  * The script is /home/x_fisherh/datbin/ingest/downloadGFS.py
  * The log file is /home/x_fisherh/datlog/get_gfs4.py_output
  * The files end up in /lustre/project/k1206/datainput/gfs4

* 50 22,23 * * * /lustre/project/k1206/x_fisherh/datbin/ingest/get_sst083.csh >& /lustre/project/k1206/x_fisherh/datlog/get_sst083.cron_output
  * **Downloads 1/12 degree sea surface temperatures**

* 10,30,50 * * * * /lustre/project/k1206/x_fisherh/datbin/ingest/curl_madis.pl >&! /lustre/project/k1206/x_fisherh/datlog/curl_madis.cron_output**
  * **Downloads MADIS files**

* 56 * * * * /usr/bin/date > /lustre/project/k1206/x_fisherh/crontab.check
  * **Writes a file every hour so checks can be made to see if crontab is running**

* 30 10 * * * /lustre/project/k1206/x_fisherh/datbin/ingest/getecmwf >& /lustre/project/k1206/x_fisherh/datlog/get_ecmwf.log
  * **Downloads ECMWF data from a different NCM machine**

* 30 20 * * * /lustre/project/k1206/x_fisherh/datbin/ingest/get_pmeobs_gamep >& /lustre/project/k1206/x_fisherh/datlog/get_pmeobs.log
  * **Downloads NCM local surface observations and soundings**

* 55 * * * * /lustre/project/k1206/x_fisherh/datbin/ingest/wget_satRadiance.pl >& /lustre/project/k1206/x_fisherh/datlog/wget_satRadiance.log
  * **Downloads satellite radiance data**

* Scrubbing data lines, each entry scrubs a different directory
  * 10 0 * * *   /lustre/project/k1206/x_fisherh/bin/scrub 2 /lustre/project/k1206/datainput/gfs4 >& /dev/null
  * 15 0 * * *   /lustre/project/k1206/x_fisherh/bin/scrub 2 /lustre/project/k1206/datainput/gfs3 >& /dev/null
  * 20 0 * * *   /lustre/project/k1206/x_fisherh/bin/scrub 2 /lustre/project/k1206/datainput/madis-input-nc >& /dev/null
  * 25 0 * * *   /lustre/project/k1206/x_fisherh/bin/scrub 2 /lustre/project/k1206/datainput/madis_decoded >& /dev/null
  * 30 0 * * *   /lustre/project/k1206/x_fisherh/bin/scrub 2 /lustre/project/k1206/datainput/sat_radiance >& /dev/null
  * 40 0 * * *   /lustre/project/k1206/x_fisherh/bin/scrub 2 /lustre/project/k1206/datainput/sst083 >& /dev/null
  * 50 0 * * *   /lustre/project/k1206/x_fisherh/bin/scrub 2 /lustre/project/k1206/datainput_raw/ncep_prepbufr >& /dev/null
  * 55 0 * * *   /lustre/project/k1206/x_fisherh/bin/scrub 2 /lustre/project/k1206/datainput/ncep_prepbufr_decoded >& /dev/null
  * 55 0 * * *   /lustre/project/k1206/x_fisherh/bin/scrub 6 /lustre/project/k1206/datainput/ecmwf >& /dev/null
  * 55 0 * * *   /lustre/project/k1206/x_fisherh/bin/scrub 3 /lustre/project/k1206/datainput/pme_obs >& /dev/null
  * 10 1 * * *   /lustre/project/k1206/x_fisherh/bin/scrub -d 4 /scratch/x_fisherh/cycles/GWPME/GRM
  * 30 1 * * *   /lustre/project/k1206/x_fisherh/bin/scrub -d 1 /lustre/project/k1206/x_fisherh/distrib/GWPME

* 30 2,14 * * * /lustre/project/k1206/x_fisherh/distrib/push2webserver.sh >& /dev/null
  * **This pushes image files and mobile grib files to the web server**

* 40 3,9,15,21 * * * /bin/csh -c "/lustre/project/k1206/x_fisherh/GMODJOBS/GWPME/scripts/submitCycleMM.csh -f /lustre/project/k1206/x_fisherh/GMODJOBS/GWPME/scripts/env_vars.csh >& /lustre/project/k1206/x_fisherh/GMODJOBS/GWPME/logs/GWPME.cronlog"
  * **This is what starts the model running**

* 16 21 * * 0 /lustre/project/k1206/x_fisherh/GMODJOBS/GWPME/scripts/coldstart.csh /lustre/project/k1206/x_fisherh/GMODJOBS/GWPME/scripts/env_vars.csh >& /lustre/project/k1206/x_fisherh/GMODJOBS/GWPME/logs/GWPME.coldstart
  * **This does a cold start on the model once a week**

* 30 10 * * * /bin/bash -c  "/lustre/project/k1206/x_fisherh/dust_plots/run_0Z.sh >& /lustre/project/k1206/x_fisherh/datlog/dust_plots0Z.log"
  * **runs the Dust model plots for 0Z**
* 30 22 * * * /bin/bash -c  "/lustre/project/k1206/x_fisherh/dust_plots/run_12Z.sh >& /lustre/project/k1206/x_fisherh/datlog/dust_plots12Z.log"
  * **Runs the Dust model plots for 12Z**
