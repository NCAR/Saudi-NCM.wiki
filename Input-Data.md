
/lustre/project/k1206/datainput is where the input data for the WRF model is gathered.

Subdirectories include:

ecmwf  
gfs4   
madisDecoded  
madis-input-nc  
pme_obs  
sat_radiance  
sounding  

* ecmwf
  * The download if ecmwf is controlled by the script
  * getecmwf
  * Currently located in /lustre/project/k1206/x_fisherh/datbin/ingest
* gfs4
  * The download of gfs4 is controlled by
  * downloadGFS.py
  * Currently located in /lustre2/project/k1206/x_fisherh/datbin/ingest/
  * Parameters required are number of hours in the past you are requesting data and gfs4
  * There is a working example in the crontab
* madisDecoded
  * madisDecoded is a link to a directory where both PME obs and MADIS are reformatted to little_R
* madis_input_nc 
  * This directory contains the raw madis file download and is controlled by the script
  * curl_madis.pl
  * Located in the same directory as the others above
* pme_obs
  * This directory contains the raw PME observation files
  * Controlled by get_pmeobs_gamep
  * Located in the same directory as the others above
* satellite_radiance
  * Currently we do not have a source for satellite radiance data but hope to find one
* sounding
  * This contains sounding data also gathere with the get_pmeobs_gamep script