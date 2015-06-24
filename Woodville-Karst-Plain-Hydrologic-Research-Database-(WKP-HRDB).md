###Download Instructions

Download the latest version of the WKP-HRDB [the FDEP/FGS FTP site](ftp://ftp.dep.state.fl.us/pub/outgoing/FGS/KORI/). 

###Importation Steps  
#### Using pgAdmin III
>
1. Download a copy of WKP-HRDB database to your local machine.  It is recommended that you use the .backup version as it is compressed and substantially smaller than the plain .sql version. However, the .sql version is available if you experience problems with the .backup format.  
2. Connect to your database server in pgAdmin. 
3. Create a new database on your PostgreSQL database server by right clicking on the "Databases" tree in the pgAdmin object browser. 
4. Under the _Properties_ tab, set the name of the new database to _wkp_hrdb_ and the owner to _postgres_.
5. Under the _Definition_ tab, set _Encoding_ to _UTF8_ and _Template_ to _template1_.
6. Click _OK_ to create the database
7. After the server has created the database, you will see it appear in the _Database_ catalog tree in the pgAdmin object browser. If you do not see the database, right click on the _Database_ item and select "refresh."
8. Right click on the _wkp_hrdb_ database in the pgAdmin object browser. Select _Restore_
9. In the restore dialog, set the _Format_ parameter to _Custom or Tar_, the _Filename_ parameter to the path of your local copy of the database file, and the _Rolename_ parameter to _postgres_.
10. Click _Restore_. The database will restore with _Exit Code 1_ and report errors. This is normal. 
11. When the restore is done, highlight the wkp_hrdb in the pgAdmin object explorer and click the _sql button_.
12. Run the following code:  
`VACUUM ANALYZE;`

####Using psql
>
1. From the command line, execute the following psql call:    
$`psql wkp_hrdb < path_to_database_file.backup`
2. Log in to the database server using psql
$`psql -h localhost -U postgres -d wkp_hrdb`
3. Run the following commands in psql
wkp_hrdb=#`VACUUM ANALYZE;`
wkp_hrdb=#`\q`
  
###Important TIMESTAMP WITH TIME ZONE information 
All dates and times in the WKP-HRDB are stored as the PostgreSQL type TIMESTAMP WITH TIME ZONE. All timestamps for sensor observations were converted to UTC before importation into the database. However, the PostgreSQL default installation sets the server timezone to the timezone of the local operating system; while the timestamps will be stored in UTC, any queries will return timestamps with the timezone of the server's operating system. This can be problematic in dealing with EST/EDT, as these can result in multiple observations for the same timestamp, and it is recommended UTC timestamps are always used when accessing and viewing the database.  
  
The default timezone for the database can be changed in one of two ways:  

1. Alter the postgresql.conf files for PostgreSQL and set the default timezone to UTC. Refer to the PostgreSQL documentation on how to do this.  This is preferred method, but not applicable if you have other databases that utilize timestamps on your database server.  

2. After restoring the wkp_hrdb database, execute the following SQL statement in pgAdmin or psql:  
`ALTER DATABASE wkp_hrdb SET timezone TO UTC;`

This will ensure that the server always returns UTC timestamps to the client and that no problems occur with EST/EDT. 

Note that most "helpful" clients such as R will still automatically convert the UTC timestamps to your native OS timezone even if you set the session timezone as UTC on the PostgreSQL server. Solving this issues depends upon the specifics of your client application and resolving it for every possible client is outside the scope of this documentation; however, how to manage this issue in R is discussed in the Using rkori page.




