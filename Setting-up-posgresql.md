## Introduction  
  
We have to setup postgresql for keeping indexes to PITZ DAQ data  
  
  
## Setup the service  

```bash
postgresql-setup initdb
systemctl start postgresql.service
systemctl enable postgresql.service
```  
  
  
## Setup authentication  
  
In the beginning, we will remove any authentification mechanism. For this, we will change the content of the file `pg_hba.conf`. In the case of SL7 this files full path is following: `/var/lib/pgsql/data/pg_hba.conf`.  
There we should replace the line  
  
```conf
local   all             all                                     peer
```

to  
  
```conf
local   all             all                                     trust
```
  
  
## Adding password for initial postgres user    
  
Now we are able able to use `psql` command using this   
  
```bash
psql -U postgres
```
