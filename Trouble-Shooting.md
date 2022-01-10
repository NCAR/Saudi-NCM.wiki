## Model is not running
* Check to see if crontab is working
  * cd /home/<user name>
    * check the timestamp on crontab.check
      * ls -l crontab.check
    * If it is not current try crontab -l
    * If that is blank - you need to re-install your crontab
      * cd /home/<username>/cron
      * crontab crontab.now