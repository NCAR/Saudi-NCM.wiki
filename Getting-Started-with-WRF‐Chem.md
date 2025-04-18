cd /scratch/project/k10082/"your test directory from WRF"  like cd /scratch/project/k10082/user_test

cp -r /scratch/project/k10082/ncm_ops/Dust_realtime/WPS00Z .

cp -r /scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z .

cp -r /scratch/project/k10082/ncm_ops/Dust_realtime/plots.GFS .
***

cd WPS00Z 

edit submit_run_wps.sh

change this line "cd /scratch/project/k10082/ncm_ops/Dust_realtime/WPS00Z" to your directory


edit runwps_all_realtime.sh 

change this line "cd /scratch/project/k10082/ncm_ops/Dust_realtime/WPS00Z" to your directory

run submit_run_wps.sh
***

cd ../WRF00Z

edit submit_run_real_wrf.sh

change "cd /scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z" to your directory

edit runreal_runwrf_realtime.sh

change all instances of /scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z to your directory

edit submit_subset_00.sh

change "cd /scratch/project/k10082/ncm_ops/Dust_realtime/plots.GFS" to your plots.GFS directory

wait for the WPS task to be done

run submit_run_real_wrf.sh
***

cd plots.GFS

edit subset_00.sh

change "cd /scratch/project/k10082/ncm_ops/Dust_realtime/plots.GFS" to your plots.GFS directory

change "mv *gif /scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z" to "mv *gif \/your directory\/"

edit subset_variables_D02_GFS00Z_realtime.ncl

change "dir = \"/scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z\"" to your directory

edit plot_AOD_600nm_00Z.ncl 

change "dir = \"/scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z\"" to your directory

edit plot_DUST_all_00Z.ncl

change "dir = \"/scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z\"" to your directory

edit plot_DUST_surface_00Z.ncl

change "dir = \"/scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z\"" to your directory

**The above steps can be repeated for WPS00Z+WRF00Z and WPS00Z.ECMWF+WRF00Z.ECMWF**



