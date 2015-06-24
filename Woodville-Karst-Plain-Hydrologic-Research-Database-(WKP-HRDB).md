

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
  
This will ensure that the server always returns UTC timestamps to the client and that no problems occur with EST/EDT. Note that some "helpful" clients such as R will still automatically convert the UTC timestamps to your native OS timezone even if you set the session timezone in PostgreSQL. Solving this issues depends upon the specifics of your client application, and is outside the scope of this documentation.
  
**Database Diagram as of 2015-02-23**
[![Diagram 2015-02-23](http://i.imgur.com/23kPhFS.png)](http://i.imgur.com/23kPhFS.png)




