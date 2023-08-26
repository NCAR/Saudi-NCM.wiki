## Model is not running
* Check to see if crontab is working
  * cd /home/<user name>
    * check the timestamp on crontab.check
      * ls -l crontab.check
    * If it is not current try crontab -l
    * If that is blank - you need to re-install your crontab
      * cd /home/\<username\>/cron
      * crontab crontab.now
* Check to see if the input data is available
  * ls -l /lustre/project/k1206/datainput/gfs4
    * if the GFS data is not current check the logs for errors
    * less /home/\<username\>/datlog/get_gfs4.py_output

## Model is running slow
  * Check the queue and see if the jobs are stacked up
    * squeue -o "%.6a %.8A %.18E %25j %.5M %t %u %.4C" | grep k1206
    * if shaheen is running slow there is not much you can do

## Model is only doing a 24 hour prediction
  * The model is probably failing and every cycle is a cold start
  * check the logs in /scratch/\<username\>/GMODJOBS/logs for errors

## Check on the queue or status of a particular job
  * sacct -l -j 32921593
  * sacct

## Dust Model
The most common reason for the model crashes is the missing or incomplete downloading of the input GFS or ECMWF data. Currently each GFS-driven WRF-Chem run is out to 6 days and each ECMWF-driven WRF-Chem run is out to 5 days. If none or not enough of the input GFS data or the ECMWF data are available, then the runs will not be started. In this case, it is also not possible to restart the model runs since there is not a complete initialization gridded fields.

The second common reason for the model crashes is the longer waiting time for the runs to start. The start date and the end date of each run are set dynamically in the run script and the start date should be the same day as the model run starts. If the waiting time is too long and the model run starts the next day then the model runs will crash. In this case, manually adjusting the namelist files and the runs could be restarted.

The third common reason for the model crashes is related to model instability issue. If CFL error or imbalance surface energy occurs, then the model run will be stopped. In this case, reducing the time step or choosing another PBL option or land surface model option for this run may work.

During each system maintenance of Shaheen, the crontab jobs are stopped and removed. It is important to restart the crontab jobs after each system maintenance by doing the following:

cd /project/k1206/Dust_realtime/crontab.files
crontab crontab.file.use
Note: The GFS-driven and ECMWF-driven WRF-Chem runs can be set to run out to longer than 5 or 6 days, for example, 10 days, as long as the input GFS data and ECMWF data are available for that long period.

