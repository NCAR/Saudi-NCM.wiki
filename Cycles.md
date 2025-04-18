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
    * WPS00Z  WRF00Z  WPS12Z  WRF12Z  WPS00Z.ECMWF  WRF00Z.ECMWF  plots.GFS  plots.ECMWF
    * WPS00Z: WPS runs for the 00Z GFS data
    * WRF00Z: WRF-Chem runs for the 00Z GFS data, forecast out to 10 days
    * WPS12Z: WPS runs for the 12Z GFS data
    * WRF12Z: WRF-Chem runs for the 12Z GFS data, forecast out to 10 days
    * plots.GFS: subset the dust variables and make dust plots for the GFS runs

    * WPS00Z.ECMWF: WPS runs for the 00Z ECMWF data
    * WRF00Z.ECMWF: WRF-Chem runs for the 00Z ECMWF data, forecast out to 6 days
    * plots.ECMWF: subset the dust variables and make dust plots for the ECMWF runs