
/lustre/project/k1206/datainput is where the input data for the WRF model is gathered.

Subdirectories include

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
  * currently located in /lustre/project/k1206/x_fisherh/datbin/ingest
* gfs4
  * The download of gfs4 is controlled by
  * downloadGFS.py
  * currently located in /lustre2/project/k1206/x_fisherh/datbin/ingest/
  * parameters required are number of hours in the past you are requesting data and gfs4
  * there is a working example in the crontab
* madisDecoded
  * madisDecoded is a link to a directory where both PME obs and MADIS are reformatted to little_R
* madis_input_nc 
  * This directory contains the raw madis file download and is controlled by the script
  * curl_madis.pl
  * located in the same directory as the others above
* pme_obs
  * This directory contains the raw PME observation files
  * controlled by get_pmeobs_gamep
  * located in the same directory as the others above
* satellite_radiance
  * currently we do not have a source for satellite radiance data but hope to find one
* sounding
  * This contains sounding data also gathere with the get_pmeobs_gamep script