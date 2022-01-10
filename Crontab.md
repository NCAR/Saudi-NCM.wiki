[Current crontab 1/1/2021](https://github.com/NCAR/GAMEP/blob/master/home/cron/crontab.now)

The crontab on shaheen only exists on the interactive node cdl2 and should not be installed anywhere else

Individual entries
* 30 4,10,16,22 * * * /home/x_fisherh/datbin/ingest/downloadGFS.py 7 gfs4 >& /home/x_fisherh/datlog/get_gfs4.py_output
  * This downloads GFS4 (.5 degree) 
  * The script is /home/x_fisherh/datbin/ingest/downloadGFS.py
  * The log file is /home/x_fisherh/datlog/get_gfs4.py_output
  * The files end up in /lustre/project/k1206/datainput/gfs4