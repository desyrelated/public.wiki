## Introduction  
  
We have to setup postgresql for keeping indexes to PITZ DAQ data  
  
  
## Setup the service  

```bash
postgresql-setup initdb
systemctl start postgresql.service
systemctl enable postgresql.service
``` 
