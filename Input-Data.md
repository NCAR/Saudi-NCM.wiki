
/project/k10082/ncm_ops/datainput is where the input data for the WRF model is gathered.

Subdirectories include:

ecmwf  
gfs4  
madis_decoded  
madis-input-nc  
pme_obs  
sat_radiance 
sounding  

* ecmwf
  * The ecmwf data is downloaded by NCM and is pushed to Shaheen
* gfs4
  * The download of gfs4 is controlled by
  * downloadGFS.py
  * Currently located in /project/k10082/ncm_ops/datbin/ingest/
  * Parameters required are number of hours in the past you are requesting data and gfs4
  * There is a working example in the crontab
* madis_decoded
  * This directory holds the MADIS data in little_R format
* madis_input_nc 
  * This directory contains the raw MADIS files downloaded by the script
  * curl_madis.pl
  * Currently located in /project/k10082/ncm_ops/datbin/ingest/
  * (Data feed to this directory is discontinued; NCM downloads and processes the MADIS files on an NCM server)
* pme_obs
  * This directory contains the raw PME observation files
  * Controlled by get_pmeobs_gamep
  * Currently located in /project/k10082/ncm_ops/datbin/ingest/
  * (Data feed to this directory is discontinued)
* satellite_radiance
  * Currently we do not have a source for satellite radiance data but hope to find one
* sounding
  * This contains sounding data also gather with the get_pmeobs_gamep script
  * (Data feed to this directory is discontinued)