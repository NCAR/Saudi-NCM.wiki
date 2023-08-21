## Model is not running
* Check to see if crontab is working
  * cd /home/<user name>
    * check the timestamp on crontab.check
      * ls -l crontab.check
    * If it is not current try crontab -l
    * If that is blank - you need to re-install your crontab
      * cd /home/<username>/cron
      * crontab crontab.now
* Check to see if the input data is available
  * ls -l /lustre/project/k1206/datainput/gfs4
    * if the GFS data is not current check the logs for errors
    * less /home/<username>/datlog/get_gfs4.py_output

## Model is running slow
  * Check the queue and see if the jobs are stacked up
    * squeue -o "%.6a %.8A %.18E %25j %.5M %t %u %.4C" | grep k1206
    * if shaheen is running slow there is not much you can do

## Model is only doing a 24 hour prediction
  * The model is probably failing and every cycle is a cold start
  * check the logs in /scratch/<username>/GMODJOBS/logs for errors

## Check on the queue or status of a particular job
  * sacct -l -j 32921593
  * sacct