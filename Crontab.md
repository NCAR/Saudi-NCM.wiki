[Current crontab 1/1/2021](https://github.com/NCAR/GAMEP/blob/master/home/cron/crontab.now)

The crontab on shaheen only exists on the interactive node cdl2 and should not be installed anywhere else

Crontab on shaheen is unfortunately in Saudi time (GMT+3) so any timing you want to do in UTC needs to add three hours
i.e. we usually start cycles at 0Z, 6Z, 12Z and 18Z which will show up in the crontab as 3,9,15,21

Individual entries
* 30 4,10,16,22 * * * /home/x_fisherh/datbin/ingest/downloadGFS.py 7 gfs4 >& /home/x_fisherh/datlog/get_gfs4.py_output
  * downloads GFS4 (.5 degree) 
  * The script is /home/x_fisherh/datbin/ingest/downloadGFS.py
  * The log file is /home/x_fisherh/datlog/get_gfs4.py_output
  * The files end up in /lustre/project/k1206/datainput/gfs4

* 50 22,23 * * * /lustre/project/k1206/x_fisherh/datbin/ingest/get_sst083.csh >& /lustre/project/k1206/x_fisherh/datlog/get_sst083.cron_output
  * **Downloads 1/12 degree sea surface temperatures**

* 10,30,50 * * * * /lustre/project/k1206/x_fisherh/datbin/ingest/curl_madis.pl >&! /lustre/project/k1206/x_fisherh/datlog/curl_madis.cron_output**
  * **Downloads MADIS files**

* 56 * * * * /usr/bin/date > /lustre/project/k1206/x_fisherh/crontab.check
  * **Writes a file every hour so you can check to see if crontab is running**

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
