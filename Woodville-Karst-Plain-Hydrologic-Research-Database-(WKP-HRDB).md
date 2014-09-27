The Woodville Karst Plain Hydrologic Research Database (WKP-HRDB) is a PostgreSQL 9.1.14 database designed to facilitate access to and manipulation of the Florida Geological Survey's sensor data, as well as other sources of open data in the immediate region of Wakulla Spring.  
  
PostgreSQL is an open-source, multi-OS database platform that supports access through many popular programming and statistical languages like Python and R. PostgreSQL can be obtained for free at the [PostgreSQL download page.](http://www.postgresql.org/download/). A tutorial for setting up a PostgreSQL server and accessing it is outside the scope of this wiki - however, PostgreSQL is well documented and new users should refer to [the PostgreSQL documentation](http://www.postgresql.org/docs/9.1/static/) for complete installation and setup instructions.  The administration tool pgAdmin III is installed by default with the installer, and is highly recommended for managing the database and viewing metadata.

**Download and Importation Instructions**  
The WKP-HRDB can be downloaded from: <ftp://ftp.dep.state.fl.us/pub/outgoing/FGS/KORI/>. Full metadata for columns and tables is listed in the table and column comments within the database. The following steps will allow you to import the WKP-HRDB into your local PostgreSQL database server:  
  

1. Download a copy of WKP-HRDB database to your local machine.  It is recommended that you use the .backup version as it is substantially smaller than the plain .sql version. However, if you experience problems with the .backup version, the .sql version is available.  
2. Create a new database on your PostgreSQL database server called "_wkp_hrdb_" using template1 as your template database and UTF-8 as your encoding scheme.
3. Right click on the new database in pgAdmin III and select "restore". Point pgAdmin to your local copy of the database and click OK.  
  
**Important TIMESTAMP WITH TIME ZONE information**  
All dates and times in the WKP-HRDB are stored as the PostgreSQL type TIMESTAMP WITH TIME ZONE. All timestamps for sensor observations were converted to UTC before importation into the database. However, the PostgreSQL default installation sets the server timezone to the timezone of the local operating system; while the timestamps will be stored in UTC, any queries will return timestamps with the timezone of the server's operating system. This can be problematic in dealing with EST/EDT, as these can result in multiple observations for the same timestamp, and it is recommended UTC timestamps are always used when accessing and viewing the database.  
  
The default timezone for the database can be changed in one of two ways:  

1. Alter the postgresql.conf files for PostgreSQL and set the default timezone to UTC. Refer to the PostgreSQL documentation on how to do this.  This is preferred method, but not applicable if you have other databases that utilize timestamps on your database server.  

2. After restoring the wkp_hrdb database, execute the following SQL statement:  
`ALTER DATABASE wkp_hrdb SET timezone TO UTC;`

Additionally, when accessing the database from certain clients, the database server might convert timestamps to the timezone of your client's local OS. To prevent this, use the following SQL statement at the start of each new session with the database server, prior to executing any queries:  
`SET SESSION TIME ZONE UTC;`  
  
This will ensure that the server always returns UTC timestamps to the client and that no problems occur with EST/EDT.  
  
**Tables Currently in the WKP-HRDB**
* _deploy_info_: The deploy info table holds deploy_key IDs for the sensor data. The deploy_info.deploy_key column is necessary to access the sensor data from the individual tables.  
* _falmouth_: The famouth table holds the Falmouth 2D-ACM data that includes 1.57 million observations by the Falmouth sensors. This data is indexed by the foreign key deploy_key, which is found in the deploy_info table. Specifications for these fields can be found in the column comments.  
* _usgs_groundwater_: The usgs_groundwater table contains data downloaded from the USGS on 2014-04-11. This table contains 55,3650 rows recording groundwater elevations, taken from the USGS groundwater monitor well in Crawfordville. This table covers the period 2007-10-01 to 2014-04-11.  
 
**Coming Additions to the WKP-HRDB**
* _insitu_: A table containing the FGS surficial network data from the insitu loggers. Planned for October.
* _global_: A table containing the FGS surficial network data from the global loggers. Planned for October
* _Various Dye Trace_: Table(s) containing the raw data for various dye traces conducted by the FGS. Planned for early 2015.
* _Various CDO_: Table(s) containing various data from various NOAA Climate Data Office (CDO) sensors in the region. Planned for October
* ...plus more as new data sources are found and imported.



