[Current crontab 04/06/2025](https://github.com/NCAR/GAMEP/blob/master/home/cron/crontab.now)

The crontab on shaheen only exists on the interactive node login5 and should not be installed anywhere else

Crontab time installed on shaheen uses local time (GMT+3) so any model operations needs to be set in UTC.  Therefore, three (3) hours need to be added to crontab configuration (e.g., cycles start at 0 UTC, 6 UTC, 12 UTC, and 18 UTC which will be configured in crontab as 3,9,15,21)

Individual entries
* 30 4,10,16,22 * * * python3 /project/k10082/ncm_ops/datbin/ingest/downloadGFS.py 7 gfs4 >& /home/x_zhangy/datlog/get_gfs4.py_output
  * downloads GFS4 (0.5 degree; 0.25 degree GFS products too large to be used with the current bandwidth limitations)
  * The script is /project/k10082/ncm_ops/datbin/ingest/downloadGFS.py
  * The log file is /home/x_zhangy/datlog/get_gfs4.py_output
  * The files end up in /project/k10082/ncm_ops/datainput/gfs4

* 56 * * * * /usr/bin/date > /project/k10082/ncm_ops/crontab.check
  * **Writes a file every hour so checks can be made to see if crontab is running**


* 10 0 * * *   /project/k10082/ncm_ops/bin/scrub 2 /project/k10082/ncm_ops/datainput/gfs4 >& /dev/null
* 10 1 * * *   /project/k10082/ncm_ops/bin/scrub -d 4 /scratch/project/k10082/ncm_ops/cycles/GWPME/GRM
* 30 1 * * *   /project/k10082/ncm_ops/bin/scrub -d 1 /scratch/project/k10082/ncm_ops/distrib/GWPME
  * **Scrubbing data lines, each entry scrubs a different directory**

* 30 2,14 * * * /project/k10082/ncm_ops/distrib/push2webserver.sh >& /dev/null
  * **This pushes image files and mobile grib files to the web server**

* 40 3,9,15,21 * * * /bin/csh -c "/scratch/project/k10082/ncm_ops/GMODJOBS/GWPME/scripts/submitCycleMM.csh -f /scratch/project/k10082/ncm_ops/GMODJOBS/GWPME/scripts/env_vars.csh >& /scratch/project/k10082/ncm_ops/GMODJOBS/GWPME/logs/GWPME.cronlog"
  * **This is what starts the WRF-RTFDDA model cycling runs**

* 16 21 * * 0 /scratch/project/k10082/ncm_ops/GMODJOBS/GWPME/scripts/coldstart.csh /scratch/project/k10082/ncm_ops/GMODJOBS/GWPME/scripts/env_vars.csh >& /scratch/project/k10082/ncm_ops/GMODJOBS/GWPME/logs/GWPME.coldstart
  * **This does a cold start run of the WRF-RTFDDA model once a week**

* 50 07 * * * csh /scratch/x_zhangy/datainput/gfs4/get_GFS_0p50_00Z.csh >&/scratch/x_zhangy/datainput/gfs4/get_GFS_0p50_00Z.info
* 50 19 * * * csh /scratch/x_zhangy/datainput/gfs4/get_GFS_0p50_12Z.csh >&/scratch/x_zhangy/datainput/gfs4/get_GFS_0p50_12Z.info
  * **These download the 00Z and 12Z GFS data for running dust model. This way of downloading is faster than using downloadGFS.py so the dust model can be run earlier**

* 30 08 * * * sh /scratch/x_zhangy/Dust_realtime/WPS00Z/submit_run_wps.sh
* 00 09 * * * sh /scratch/x_zhangy/Dust_realtime/WRF00Z/submit_run_real_wrf.sh &> /scratch/x_zhangy/Dust_realtime/WRF00Z/submit_run_real_wrf.log
  * **These launch the 00Z GFS-driven dust run and subset the dust variables and make dust plots**

* 30 20 * * * sh /scratch/x_zhangy/Dust_realtime/WPS12Z/submit_run_wps.sh
* 00 21 * * * sh /scratch/x_zhangy/Dust_realtime/WRF12Z/submit_run_real_wrf.sh &> /scratch/x_zhangy/Dust_realtime/WRF12Z/submit_run_real_wrf.log
  * **These launch the 12Z GFS-driven dust run and subset the dust variables and make dust plots**

* 50 11 * * * sh /scratch/x_zhangy/Dust_realtime/WPS00Z.ECMWF/submit_run_wps.sh
* 20 12 * * * sh /scratch/x_zhangy/Dust_realtime/WRF00Z.ECMWF/submit_run_real_wrf.sh &> /scratch/x_zhangy/Dust_realtime/WRF00Z.ECMWF/submit_run_real_wrf.log
  * **These launch the 00Z ECMWF-driven dust run and subset the dust variables and make dust plots**
