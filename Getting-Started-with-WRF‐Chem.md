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

change all instances of "/scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z" to your directory

edit submit_subset_00.sh

change "cd /scratch/project/k10082/ncm_ops/Dust_realtime/plots.GFS" to your plots.GFS directory

wait for the WPS task to be done

run submit_run_real_wrf.sh
***

cd plots.GFS

edit subset_00.sh

change "cd /scratch/project/k10082/ncm_ops/Dust_realtime/plots.GFS" to your plots.GFS directory

change "mv *gif /scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z" to "mv *gif \/your directory\/"

edit subset_variables_GFS00Z_realtime.ncl

change "dir = \"/scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z\"" to your directory

edit plot_AOD_600nm_00Z.ncl 

change "dir = \"/scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z\"" to your directory

edit plot_DUST_all_00Z.ncl

change "dir = \"/scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z\"" to your directory

edit plot_DUST_surface_00Z.ncl

change "dir = \"/scratch/project/k10082/ncm_ops/Dust_realtime/WRF00Z\"" to your directory

**The above steps can be repeated for WPS12Z+WRF12Z+plots.GFS and WPS00Z.ECMWF+WRF00Z.ECMWF+plots.ECMWF**

**Note: extra steps for running WPS00Z.ECMWF**

ECMWF files contain both grib1 and grib2 data and WPS does not like mixed data.

Extra steps are implemented to separate grib1 data from grib2 data using wgrib.exe.

These steps are listed as below:

for ff in \`ls -1 P1D*001\`

do

echo \${ff}

rm -f list.grib1

./wgrib.exe -s \${ff} > list.grib1

./wgrib.exe -i \${ff} -o \${ff}.grib1 -grib < list.grib1

rm -f list.grib1

done

rm -f P1D*001



