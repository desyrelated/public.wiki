## Introduction  
  
postgresql server in use is dads-spweiv.desy.de. This server is supported by HH colleagues. The DB name that PITZ has there is pitzdaq. There are 3 DB users.  
 1. ``pitzdaq_rd``: user has only read permission to existing data. 
 2. ``pitzdaq``: this user is able to insert data to existing tables  
 3. ``pitzdaq_adm``: this user has all privileges of the user ``pitzdaq`` plus the user is able to create/delete/modify tables.  
  
  
## How to run DB-related software  
  
The user ``pitzdaq`` is used by DAQ collectors to insert data into existing tables. But before this DB tables should be created