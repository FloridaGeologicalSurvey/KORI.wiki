#General Information and Organization

The database currently holds two organizational schema. These schema are functional in that they separate primary data that was acquired by the Florida Geological Survey from data that was acquired from other public data sources.  
  
The default schema _public_ contains the data that originates from the FGS and FGS funded grants.
The _extra_ schema contains data from other public data sources, such as the NOAA Global Historical Climatology Network, USGS groundwater monitoring wells, etc.  The tables in each schema are detailed in their respective sections below. 
  
A _citations_ table is planned for late 2015 that lists each table in the database, the source of the data, and a recommended citation.  

In addition to the tables contained in the database, the _public_ schema contains a number of convenience views for accessing the data from client applications. See the *Views* section below. 

Metadata for each detailing the unit of measurement recorded by a given column is included in the database as comments on the fields. These comments are displayed by default in pgAdmin III. In psql, the `\d+` command is used to view comments, e.g. `\d+ falmouth` or `\d+ extra.ghcn`

##Database Diagram
Click for high-resolution version.  
**Note:** Database diagram is currently NOT up to date. No underlying table relationships have changed. However, some tables in the _extra_ schema have changed names (e.g. _noaa_coops_ to _coops_) or new tables have been added.

[![WKP-HRDV v1.0.0](http://i.imgur.com/iJRwpig.png)](http://i.imgur.com/iJRwpig.png)  
  
##The _public_ schema

In PostgreSQL, the _public_ schema is the default schema. In the WKP-HRDB, the public schema is used to hold any data acquired by the FGS.  This is largely a matter of convenience: tables in _public_ do not need to be addressed using dot notation when constructing an SQL query.  
  
The primary tables that organize _public_ are the _sites_ and _deploy_info_. These two tables contain metadata necessary to make sense of the data stored in the _falmouth_ and _insitu_ tables: _sites_ contains the location regarding the physical location of the monitoring site, and the _deploy_info_ table contains the records of what sensors were deployed at each site, and when.  
  
Technically, the _sites_ table is related to the _deploy_info_ table in a 1:n relationship via the _site_id_ foreign key. In turn, the _deploy_info_ table is linked in a 1:n relate to the _insitu_ and _falmouth_ tables via the _deploy_key_ foreign key. 

Logically, the relationship between these two tables can be expressed in a relatively comprehensible, non-technical manner. Each _sites_ record represents a single physical location in space where the FGS has installed a sensor. At each of these physical locations, the FGS might have deployed multiple sensors over the 15 year life of this project, and each deployment of a sensor acquires numerous rows of timestamped data. Thus, a single site denoted by a row in the _sites_ table might link to two or more deployments recorded in the _deploy_info_ table, and each deployment identified in the _deploy_info_ table links in turn to many rows in the _falmouth_ and _insitu_ tables.  

Another more concise way of expressing this relationship is the sentence "Each site has multiple sensor deployments and every deployment recorded many time series observations."  

The practical implications of this structure is that the falmouth and insitu data typically needs to be queried as follows in order to be interpretable:  
>     SELECT s.site_name, f.date_time, f.aspd  
>       FROM falmouth f  
>         INNER JOIN deploy_info d USING (deploy_key)  
>         INNER JOIN sites s USING (site_id)  
>       WHERE f.date_time >= '2009-01-01 00:00:00'; 

##The _extra_ schema  
  
The extra schema contains data tables from other government sources such as the USGS and NOAA monitoring programs.

Most tables in the _extra_ schema reproduce the metadata for each column faithfully from the original product documentation. Column names and measurement units have not been standardized across tables, and separate tables might record the same type of measurement (e.g. precipitation) in two differently named columns (e.g. prcp & precip) and in two different units (millimeters and hundredths of an inch). Checking the column comments for measurement values is not only recommended - it is at present a required step.  

Like the tables in the _public_ schema, the primary metadata table in the _extra_ schema is the _sites_ table. This table is linked in a 1:n relationship with the tables in the _extra_ schema via the _site_id_ foreign key. Queries to tables in this schema usually must be prefaced with the schema name per the SQL standard and usually resemble the following:  
>     SELECT s.site_name, coops.date_time, coops.wle AS tidal_wle
>        FROM extra.coops coops
>        INNER JOIN extra.sites s USING (site_id);

##Views  
  
A **view** in a PostgreSQL database is a stored query that the PostgreSQL server generates on demand. Even though a view is technically a query, it is treated like a table by the PostgreSQL server - meaning the user can query a view just like any other table. Views require more processing overhead than tables but they reduce the memory footprint of the database by providing a vehicle for generating custom tables that are not written to disk. Views are also useful in terms of database security, as users cannot execute INSERT and UPDATE statements on a view.  

The WKP-HRDB includes multiple views for the convenience of users, and to serve as examples in constructing custom views. 
  
The naming convention employed for views is _applicationName+tableName_modifier_. Thus, "rfalmouth is a convenience view of the falmouth table that is structured in the long form that R typically uses, whereas "excel_falmouth" is a convenience view of the falmouth data that is structured in the wide form that excel typically uses.  

As of 2015-06-24 there are 15 custom views in the _public_ schema, most written for FGS staff use. Some of these views are used by the rkori package in R.  

Documentation of these views via PostgreSQL comments is slated for late 2015.