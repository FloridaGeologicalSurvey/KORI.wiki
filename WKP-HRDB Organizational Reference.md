#Database Diagram  
> [![WKP-HRDV v1.0.0](http://i.imgur.com/iJRwpig.png)](http://i.imgur.com/iJRwpig.png)  
  

#Table Notes 
##Falmouth Table  
Current Row Count (v1.0.1): 1,577,840  
Temporal Resolution: 15 minutes to 1 hour  
Notable Values:  
* date_time - Timestamp (UTC)  
* deploy_key - Deployment key (FK deploy_info)
* aspd - Calculated vector averaged current speed in cm/s
* avdir - Calculated average direction in degrees  
* cond - Conductivity (mmho/cm)  
* temp - Water temperature (C)  
* pres - Water pressure (dbars)  
  
##Insitu Table  
Row Count (v1.0.1): ???  
Temporal Resolution: 15 minutes to 1 hour  
Notable Values:  
* deploy_key - Deployment key (FK deploy_info)
* pres - Pressure (PSI)  
* temp - Temperature (C)  
  
 
  
##Data Coverage 
>###Falmouth Table (Deep Network)
> [![Falmouth Table Coverage](http://i.imgur.com/Fwi9cU1.png)](http://i.imgur.com/Fwi9cU1.png)