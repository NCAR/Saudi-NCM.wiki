
This is a brief description of the WRF-Chem model domains and the locations of the operational runs on Shaheen.

## NCM WRF-Chem model domains

We use two different kinds of domains for the GFS-driven runs and the ECMWF-driven runs, respectively, due to the differences in the input data resolution: GFS is at 0.5-degree (~50 km) resolution and ECMWF is at 9-km resolution. The 0.25-degree resolution GFS data is currently used (but could be in the future with a high-speed network connection) because of the limited bandwidth to download products.  The download time for the 0.25 degree GFS fields doesn't allow for timely dust forecasts.

The WRF-Chem model domains are different from the WRF domains since for Saudi Arabia the dust transport from the Northern Africa and from Iraq and Iran region are important and these areas need to be included in the model domains.

A: GFS-driven WRF-Chem nested domains:

1. Two domains: 18 km and 6 km

2. Domain 1 at 18-km resolution: 397 (East-West) x 259 (North-South)

3. Domain 2 at 6-km resolution: 991 (East-West) x 601 (North-South)

![NCM_WRFChem_2domains_GFS](https://github.com/NCAR/Saudi-NCM/assets/43864416/43b4c1bf-a5d1-4cff-a0ed-c5e34d061f18)
![image](https://github.com/NCAR/Saudi-NCM/assets/43864416/f7f16b2b-6ee0-4b90-b385-b3e9236b83cb)
![NCM_WRFChem_domain2_GFS](https://github.com/NCAR/Saudi-NCM/assets/43864416/702e5e2c-0070-47c6-b824-2d4f2f5d580d)
![image](https://github.com/NCAR/Saudi-NCM/assets/43864416/7293e3b3-fed0-4fa8-9754-c752bbebe3f5)

B: ECMWF-driven WRF-Chem domain:

1. One domains: 6 km

2. Domain 1 at 6-km resolution: 991 (East-West) x 601 (North-South)

![NCM_WRFChem_domain1_ECMWF](https://github.com/NCAR/Saudi-NCM/assets/43864416/dca6757a-4d6c-48ef-a1bd-4354c81d96bd)
![image](https://github.com/NCAR/Saudi-NCM/assets/43864416/2e813a36-1988-41e3-8269-9bf2bc8ea4c3)

## NCM WRF-Chem emissions

The anthropogenic emissions data are needed for running the aerosol module GOCART (Goddard Chemistry Aerosol Radiation and Transport) within the WRF-Chem model. Figure 4 shows the emissions data for the GFS-driven WRF-Chem Domain 2 (The ECMWF-driven WRF-Chem Domain 1 is similar to the GFS-driven WRF-Chem Domain 2). Clearly, elevated emissions are located over the populated areas and industrial zones.

![E_SO2_BC_OC_PM25_d02](https://github.com/NCAR/Saudi-NCM/assets/43864416/1a336bf9-41f5-40fd-890a-7292b940ccc9)
![image](https://github.com/NCAR/Saudi-NCM/assets/43864416/94cec87b-600e-4e59-a397-c51f5f2f7e5a)

The background emissions data for OH (hydroxyl radical), H2O2 (hydrogen peroxide), NO3 (nitrate) and DMS (dimethyl sulfide) are also needed for running GOCART within the WRF-Chem model. Figure 5 shows the background emissions data.

![E_gocart_bg_d02](https://github.com/NCAR/Saudi-NCM/assets/43864416/10eb095c-6b87-46aa-a87a-9bcbc3b93ef5)
![image](https://github.com/NCAR/Saudi-NCM/assets/43864416/25a6679f-5b7c-4620-8614-5c701cb022e1)

## Operational WRF-Chem runs

There are three operational WRF-Chem runs on Shaheen each day, driven by the GFS data at 00Z, GFS data at 12Z and ECMWF data at 00Z, respectively. The GFS data are available 90% of the time but the ECMWF data are not available most of the time. The locations of the operational WRF-Chem runs on Shaheen are described in the following.
Location of the input 00Z and 12Z GFS data files is: /project/k1206/datainput/gfs4
Location of the input 00Z ECMWF data files is: /project/k1206/datainput/ecmwf

### 00Z GFS-driven WRF-Chem run

1. WPS run: /scratch/project/k1206/Dust_realtime/WPS00Z
The run script is: runwps_all_realtime.sh
The script that submits the run script in crontab is: submit_run_wps.sh
The namelist.wps template is: namelist-realtime.wps-bak
The start date and the end date of the simulations in the namelist.wps template are dynamically added by the run script.
The run script does the following: 1) creates the needed namelist.wps file, 2) links the input 00Z GFS files in this run directory, 3) runs ungrib.exe and if successful, 4) runs metgrid.exe.

2. WRF run: /scratch/project/k1206/Dust_realtime/WRF00Z
The run script is: runreal_runwrf_realtime.sh
The script that submits the run script in crontab is: submit_run_real_wrf.sh
The namelist.input template is: namelist.input-realtime-bak
The start date and the end date of the simulations in the namelist.input template are dynamically added by the run script.
The run script does the following: 1) backs up the previous run output, 2) creates the needed namelist.input file, 3) links the WPS created met_em files in this run directory, 4) runs real.exe and if successful, 5) runs wrf.exe and if successful, 6) runs the subsetting job of the WRF-Chem run output. 

### 12Z GFS-driven WRF-Chem run

1. WPS run: /scratch/project/k1206/Dust_realtime/WPS12Z
The run script is: runwps_all_realtime.sh
The script that submits the run script in crontab is: submit_run_wps.sh
The namelist.wps template is: namelist-realtime.wps-bak
The start date and the end date of the simulations in the namelist.wps template are dynamically added by the run script.
The run script does the following: 1) creates the needed namelist.wps file, 2) links the input 12Z GFS files in this run directory, 3) runs ungrib.exe and if successful, 4) runs metgrid.exe.

2. WRF run: /scratch/project/k1206/Dust_realtime/WRF12Z
The run script is: runreal_runwrf_realtime.sh
The script that submits the run script in crontab is: submit_run_real_wrf.sh
The namelist.input template is: namelist.input-realtime-bak
The start date and the end date of the simulations in the namelist.input template are dynamically added by the run script.
The run script does the following: 1) backs up the previous run output, 2) creates the needed namelist.input file, 3) links the WPS created met_em files in this run directory, 4) runs real.exe and if successful, 5) runs wrf.exe and if successful, 6) runs the subsetting job of the WRF-Chem run output. 

### 00Z ECMWF-driven WRF-Chem run

1. WPS run: /scratch/project/k1206/Dust_realtime/WPS00Z.ECMWF
The run script is: runwps_all_realtime.sh
The script that submits the run script in crontab is: submit_run_wps.sh
The namelist.wps template is: namelist-realtime.wps-bak
The start date and the end date of the simulations in the namelist.wps template are dynamically added by the run script.
The run script does the following: 1) links the input 00Z ECMWF data in this run directory, 2) runs wgrib.exe to separate the grib1 data from the grib2 data, 3) creates the needed namelist.wps file, 4) runs ungrib.exe and if successful, 5) runs metgrid.exe.
Note: The ECMWF data files contain both the grib1 data and the grib2 data. WPS (specifically ungrib.exe) won't be able to work with mixed data types and thus separating the grib1 data from the grib2 data is needed before runing ungrib.exe.

2. WRF run: /scratch/project/k1206/Dust_realtime/WRF00Z.ECMWF
The run script is: runreal_runwrf_realtime.sh
The script that submits the run script in crontab is: submit_run_real_wrf.sh
The namelist.input template is: namelist.input-realtime-bak
The start date and the end date of the simulations in the namelist.input template are dynamically added by the run script.
The run script does the following: 1) backs up the previous run output, 2) creates the needed namelist.input file, 3) links the WPS created met_em files in this run directory, 4) runs real.exe and if successful, 5) runs wrf.exe and if successful, 6) runs the subsetting job of the WRF-Chem run output. 

### Subsetting of the WRF-Chem run output to obtain the dust variables only

The WRF-Chem run output files are huge files with lots of variables. The purpose of the subsetting of the WRF-Chem run output is to write out the dust variables only. The subsetting is done by a NCL (NCAR Command Language) script. The NCL and the locations are:
1) subset_variables_D02_GFS00Z_realtime.ncl, located under /scratch/project/k1206/Dust_realtime/plots.GFS, for the 00Z GFS-drive WRF-Chem run output, called by subset_00.sh;
2) subset_variables_D02_GFS12Z_realtime.ncl, located under /scratch/project/k1206/Dust_realtime/plots.GFS, for the 12Z GFS-drive WRF-Chem run output, called by subset_12.sh;
3) subset_variables_D01_ECMWF00Z_realtime.ncl, located under /scratch/project/k1206/Dust_realtime/plots.ECMWF, for the 00Z ECMWF-drive WRF-Chem run output, called by subset_00.sh.

The NCL script does the following: 1) opens each of the hourly WRF-Chem output files, 2) reads in optical thickness variables, 3) reads in extinction coefficient variables, 4) reads in dust mixing ratio variables, 5) reads in dust loading variables, 6) reads in dust dry deposition variables, 7) reads in dust wet deposition variables, 8) reads in inverse air density variable, 9) computes dust concentrations using dust mixing radio and inverse air density, 10) outputs optical thickness, extinction coefficient, dust loading, dust dry deposition, dust wet deposition and dust concentration in a new file.

In each of the subsetted files, the following dust variables are included:
1) TAUAER1(Time, bottom_top, south_north, west_east): bin 1 layer optical thickness
2) TAUAER2(Time, bottom_top, south_north, west_east): bin 2 layer optical thickness
3) TAUAER3(Time, bottom_top, south_north, west_east): bin 3 layer optical thickness
4) TAUAER4(Time, bottom_top, south_north, west_east): bin 4 layer optical thickness
5) EXTAER1(Time, bottom_top, south_north, west_east): bin 1 layer extinction coef
6) EXTAER2(Time, bottom_top, south_north, west_east): bin 2 layer extinction coef
7) EXTAER3(Time, bottom_top, south_north, west_east): bin 3 layer extinction coef
8) EXTAER4(Time, bottom_top, south_north, west_east): bin 4 layer extinction coef
9) DUSTLOAD_1(Time, south_north, west_east): dust loading for size 1
10) DUSTLOAD_2(Time, south_north, west_east): dust loading for size 2
11) DUSTLOAD_3(Time, south_north, west_east): dust loading for size 3
12) DUSTLOAD_4(Time, south_north, west_east): dust loading for size 4
13) DUSTLOAD_5(Time, south_north, west_east): total dust loading
14) DRYDEP_1(Time, south_north, west_east): dust dry deposition for size 1
15) DRYDEP_2(Time, south_north, west_east): dust dry deposition for size 2
16) DRYDEP_3(Time, south_north, west_east): dust dry deposition for size 3
17) DRYDEP_4(Time, south_north, west_east): dust dry deposition for size 4
18) DRYDEP_5(Time, south_north, west_east): dust dry deposition for size 5
19) WETDEP_1(Time, south_north, west_east): dust wet deposition for size 1
20) WETDEP_2(Time, south_north, west_east): dust wet deposition for size 2
21) WETDEP_3(Time, south_north, west_east): dust wet deposition for size 3
22) WETDEP_4(Time, south_north, west_east): dust wet deposition for size 4
22) WETDEP_5(Time, south_north, west_east): dust wet deposition for size 5
23) DUSTCONCENTRATION_1(Time, bottom_top, south_north, west_east): dust concentration: dust size bin 1
24) DUSTCONCENTRATION_2(Time, bottom_top, south_north, west_east): dust concentration: dust size bin 2

25) DUSTCONCENTRATION_3(Time, bottom_top, south_north, west_east): dust concentration: dust size bin 3

26) DUSTCONCENTRATION_4(Time, bottom_top, south_north, west_east): dust concentration: dust size bin 4

27) DUSTCONCENTRATION_5(Time, bottom_top, south_north, west_east): dust concentration: dust size bin 5

The subsetted files are located under:
1) 00Z GFS-driven WRF-Chen run: /scratch/project/k1206/Dust_realtime/WRF00Z/YYYYMMDD00.subset
2) 12Z GFS-driven WRF-Chen run: /scratch/project/k1206/Dust_realtime/WRF00Z/YYYYMMDD12.subset
3) 00Z ECMWF-driven WRF-Chen run: /scratch/project/k1206/Dust_realtime/WRF00Z.ECMWF/YYYYMMDD00.subset

File sizes are:
Before subsetting: ~7.5 GB each file
After subsetting: ~1.3 GB each file

## Crontab entries for launching the operational WRF-Chem runs
#!/bin/bash

### Launch the 00Z GFS_driven WPS and WRF runs:
10 18 * * * sh /scratch/project/k1206/Dust_realtime/WPS00Z/submit_run_wps.sh

#15 18 * * * sh /scratch/project/k1206/Dust_realtime/plots.GFS/submit_plot_00.sh

50 18 * * * sh /scratch/project/k1206/Dust_realtime/WRF00Z/submit_run_real_wrf.sh

### Launch the 12Z GFS_driven WPS and WRF runs:
10 08 * * * sh /scratch/project/k1206/Dust_realtime/WPS12Z/submit_run_wps.sh

#15 08 * * * sh /scratch/project/k1206/Dust_realtime/plots.GFS/submit_plot_12.sh 

50 08 * * * sh /scratch/project/k1206/Dust_realtime/WRF12Z/submit_run_real_wrf.sh 

### Launch the 00Z ECMWF_driven WPS and WRF runs:
30 19 * * * sh /scratch/project/k1206/Dust_realtime/WPS00Z.ECMWF/submit_run_wps.sh

#35 19 * * * sh /scratch/project/k1206/Dust_realtime/plots.ECMWF/submit_plot_00.sh 

00 20 * * * sh /scratch/project/k1206/Dust_realtime/WRF00Z.ECMWF/submit_run_real_wrf.sh
##########

The 00Z GFS-driven WPS and WRF runs are launched at 18:10 LST and 18:50 LST, respectively.
The 12Z GFS-driven WPS and WRF runs are launched at 08:10 LST and 08:50 LST, respectively.
The 00Z ECMWF-driven WPS and WRF runs are launched at 19:30 LST and 20:00 LST, respectively.

The latest crontab file, crontab.file.use, is located under /project/k1206/Dust_realtime/crontab.files. The command to launch the crontab jobs is: "crontab crontab.file.use"

### Run time and nodes
1. Each WPS run takes about 20 minutes to complete.

2. The 00Z and 12Z GFS-driven WRF-Chem run takes about 8.5 hours to complete.

3. The 00Z ECMWF-driven WRF-Chem run takes about 6.5 hours to complete.

4. Each WPS run uses 1 node.

5. Each WRF run uses 30 nodes.

## Troubleshooting model crashes

1. The most common reason for the model crashes is the missing or incomplete downloading of the input GFS or ECMWF data. Currently each GFS-driven WRF-Chem run is out to 6 days and each ECMWF-driven WRF-Chem run is out to 5 days. If none or not enough of the input GFS data or the ECMWF data are available, then the runs will not be started. In this case, it is also not possible to restart the model runs since the input data files are not enough.
2. The second common reason for the model crashes is the longer waiting time for the runs to start. The start date and the end date of each run are set dynamically in the run script and the start date should be the same day as the model run starts. If the waiting time is too long and the model run starts the next day then the model runs will crash. In this case, manually adjusting the namelist files and the runs could be restarted.
3. The third common reason for the model crashes is related to model instability issue. If CFL error or imbalance surface energy occurs, then the model run will be stopped. In this case, reducing the time step or choosing another PBL option or land surface model option for this run may work.

During each system maintenance of Shaheen, the crontab jobs are stopped and removed. It is important to restart the crontab jobs after each system maintenance by doing the following:
1) cd /project/k1206/Dust_realtime/crontab.files
2) crontab crontab.file.use

Note: The GFS-driven and ECMWF-driven WRF-Chem runs can be set to run out to longer than 5 or 6 days, for example, 10 days, as long as the input GFS data and ECMWF data are available for that long period.