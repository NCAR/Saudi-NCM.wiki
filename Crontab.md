[Current crontab 1/1/2021](https://github.com/NCAR/GAMEP/blob/master/home/cron/crontab.now)

The crontab on shaheen only exists on the interactive node cdl2 and should not be installed anywhere else

Crontab on shaheen is unfortunately in Saudi time (GMT+3) so any timing you want to do in UTC needs to add three hours
i.e. we usually start cycles at 0Z, 6Z, 12Z and 18Z which will show up in the crontab as 3,9,15,21

Individual entries
* 30 4,10,16,22 * * * /home/x_fisherh/datbin/ingest/downloadGFS.py 7 gfs4 >& /home/x_fisherh/datlog/get_gfs4.py_output
  * This downloads GFS4 (.5 degree) 
  * The script is /home/x_fisherh/datbin/ingest/downloadGFS.py
  * The log file is /home/x_fisherh/datlog/get_gfs4.py_output
  * The files end up in /lustre/project/k1206/datainput/gfs4