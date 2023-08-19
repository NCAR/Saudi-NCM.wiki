This is a brief description of the WRF-Chem model domains and the locations of the operational runs on Shaheen.

**NCM WRF-Chem model domains**

We use two different kinds of domains for the GFS-driven WRF-Chem runs and the ECMWF-driven WRF-Chem runs, respectively, due to the differences in the input data resolution: GFS is at 0.5-degree (~50 km) resolution and ECMWF is at 9-km resolution. We don't use the 0.25-degree resolution GFS data since downloading this higher-resolution dataset on Shaheen takes a long time to complete which is not practical for operational runs.

A: GFS-driven WRF-Chem nested domains:
1. Two domains:
18 km and 6 km

2. Domain 1 at 18-km resolution:
397 (East-West) x 259 (North-South)

3. Domain 2 at 6-km resolution:
991 (East-West) x 601 (North-South)

![NCM_WRFChem_2domains_GFS](https://github.com/NCAR/Saudi-NCM/assets/43864416/9686e48a-4d1d-44eb-b858-fc39ce3087e1)


