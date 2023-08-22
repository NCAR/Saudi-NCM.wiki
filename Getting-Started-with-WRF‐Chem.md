cd /scratch/project/k1206/"your test directory from WRF"  like cd /scratch/project/k1206/amr_test

cp -r /lustre/project/k1206/Dust_TEMPLATE/WPS12Z .

cp -r /lustre/project/k1206/Dust_TEMPLATE/WRF12Z .
***

cd WPS12Z 

edit submit_run_wps.sh

change this line "cd /scratch/project/k1206/fisherh_test/WPS12Z" to your directory


edit runwps_all_realtime.sh 

change this line "cd /scratch/project/k1206/fisherh_test/WPS12Z"   to your directory

run submit_run_wps.sh
***

cd ../WRF12Z

edit submit_run_real_wrf.sh

change "cd /scratch/project/k1206/fisherh_test/WRF12Z" to your directory

edit runreal_runwrf_realtime.sh

**change all instances of fisherh_test to your directory in /scratch/project/k1206**

There should be 12 lines with fisherh_test in them

wait for the WPS task to be done

run submit_run_real_wrf.sh
***
***

### The above steps can be repeated for WPS00Z+WRF00Z and WPS00Z.ECMWF+WRF00Z.ECMWF



