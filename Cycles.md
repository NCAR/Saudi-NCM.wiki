* The working directory for the NCM WRF-RTFDDA system cycles: 
  * /scratch/project/k10082/ncm_ops/cycles/GWPME/GRM
  * example listing of this directory
    * 2025033106  2025040206  2025040406  2025040412  2025040500  2025040600  2025040606
    * cold_start.steps  critic.F.time  critic.time  data  GEAPSKEP  GEAPSTMP 
    * postprocs  restart_files  tmp  veri_dat  verify  web
  * Each time stamp (e.g., 2025033106) is a full forecast run of 72 hours initiated at that hour
  * Four (4) forecasts per day
  * postprocs is where images and grib files are created
  * web is where the gif files are store for distribution

* The working directory for the NCM Dust (WRF-Chem) system cycles: 
  * /scratch/project/k10082/ncm_ops/Dust_realtime
  * ls -l
    * WPS00Z: WPS runs for 00Z GFS data
    * WRF00Z: WRF-Chem runs driven by 00Z GFS data
    * WPS12Z: WPS runs for 12Z GFS data
    * WRF12Z: WRF-Chem runs driven by 12Z GFS data
    * plots.GFS: subset the dust variables and make dust plots for the GFS runs

    * WPS00Z.ECMWF: WPS runs for 00Z ECMWF data
    * WRF00Z.ECMWF: WRF-Chem runs driven by 00Z ECMWF data
    * plots.ECMWF: subset the dust variables and make dust plots for the ECMWF runs