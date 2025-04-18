Postproduct files like images, grib and netcdf are distributed to a variety of computers

* File/Data server
  * /project/k10082/ncm_ops/datbin/distrib/push2gamep.sh
    * This pushes netcdf and full grib files to a machine inside NCM
    * Currently 94.97.82.134
    * using kaust-data as the username
    * (This needs to be updated by NCM and NCAR)
* Web server
  * /project/k10082/ncm_ops/datbin/distrib/push2webserver.sh
  * pushes all images and smaller netcdf and grib files
  * /usr/bin/rsync -e 'ssh -i /home/x_fisherh/.ssh/saudi_ssh_key' -avCL -P --delete DUST_plots opc@158.101.229.65:/var/www/html/projects/GWPME
  * (This needs to be updated by NCM and NCAR)
    
   