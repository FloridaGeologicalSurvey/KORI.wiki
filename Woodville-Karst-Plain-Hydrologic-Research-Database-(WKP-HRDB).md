The Woodville Karst Plain Hydrologic Research Database (WKP-HRDB) is a PostGreSQL 9.1.14 database designed to facilitate access to and manipulation of the Florida Geological Survey's sensor data, as well as other sources of open data in the immediate region. PostGreSQL is an open-source, multi-OS database platform that supports access through many popular programming and statistical languages such as Python and R.  

PostgreSQL can be obtained for free at the [PostgreSQL download page.](http://www.postgresql.org/download/). A tutorial for setting up a PostgreSQL server and accessing it is outside the scope of this wiki - however, PostgreSQL is well documented and new users should refer to [the PostgreSQL documentation](http://www.postgresql.org/docs/9.1/static/) for complete installation and setup instructions.  The administration tool pgAdmin III is installed by default with the installer, and is highly recommended for managing the database and viewing metadata.

**Download and Importation Instructions**  
The WKP-HRDB can be downloaded from: <ftp://ftp.dep.state.fl.us/pub/outgoing/FGS/KORI/>. Full metadata for columns and tables is listed in the table and column comments within the database. The following steps will allow you to import the WKP-HRDB into your local PostgreSQL database server:  
  

1. Download a copy of WKP-HRDB database to your local machine.  It is recommended that you use the .backup version as it is substantially smaller than the plain .sql version. However, if you experience problems with the .backup version, the .sql version is available.  
2. Create a new database on your PostgreSQL database server called "_wkp_hrdb_" using template1 as your template database and UTF-8 as your encoding scheme.
3. Right click on the new database in pgAdmin III and select "restore". Point pgAdmin to your local copy of the database and click OK.  
  
**Tables Currently in the WKP-HRDB**
* _deploy_info_: The deploy info table holds deploy_key IDs for the sensor data. The deploy_key is necessary to access the sensor data from the individual tables.  
* _falmouth_: The famouth table holds the Falmouth 2D-ACM data. This data is indexed by the foreign key deploy_key, which is found in the deploy_info table.  
* _usgs_groundwater_: The usgs_groundwater table contains data downloaded from the USGS on 2014-04-11. This table contains groundwater elevations from the USGS groundwater monitor well in Crawfordville for the period 2007-10-01 to 2014-04-11.  
  
**Coming Additions to the WKP-HRDB**
* _insitu_: A table containing the FGS surficial network data from the insitu loggers. Planned for October.
* _global_: A table containing the FGS surficial network data from the global loggers. Planned for October
* _Various Dye Trace_: Table(s) containing the raw data for various dye traces conducted by the FGS. Planned for early 2015.
* _Various CDO_: Table(s) containing various data from various NOAA Climate Data Office (CDO) sensors in the region. Planned for October
* ...plus more as new data sources are found and imported.





