## Introduction  
  
We have to setup postgresql for keeping indexes to PITZ DAQ data.  
Before you will run and postgres application will be nice to setup following environment variable  
  
```bash
export PSQL_HISTORY=/export/doocs/server/daq_indexing_server/.psql_history
```
  
### To backup indexing DB  
  
```bash
pg_dump -U pitzdaq -W -F c -f /export/doocs/server/daq_indexing_server/backup.sql pitzdaq
```
  
  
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
host    all             all             127.0.0.1/32            ident
host    all             all             ::1/128                 ident
```

to  
  
```conf
# "local" is for Unix domain socket connections only
local   all             all                                     trust
# IPv4 local connections:
host    all             pitzdaq             127.0.0.1/32            md5
host    all             pitzdaq_rd          127.0.0.1/32         trust
# IPv6 local connections:
host    all             pitzdaq             ::1/128                 md5
host    all             pitzdaq_rd          ::1/128                trust
# Allow replication connections from localhost, by a user with the
# replication privilege.
#local   replication     postgres                                peer
#host    replication     postgres        127.0.0.1/32            ident
#host    replication     postgres        ::1/128                 ident
```
  
then  
  
```bash
systemctl reload postgresql.service
```
  
  
## Adding password for initial postgres user    
  
Now we are able able to use `psql` command using this   
  
```bash
psql -U postgres
```
  
then  
  
```sql
ALTER USER postgres PASSWORD 'ask-for-password';
```  
  
  
## Adding new user/role to Postgres  
  
within the psql we can add a new user (role) to Postgres  
  
```sql
CREATE ROLE pitzdaq WITH LOGIN PASSWORD 'ask-for-password' CREATEDB;
```

```sql
CREATE ROLE pitzdaq_rd;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO pitzdaq_rd;
```

  
We provide CREATEDB role to this new user.  
Another thing that we do from this psql session is to create DB and set pitzdaq as an owner to this.  
  
  
## Creating DB that is used for indexing  
  
```sql
CREATE DATABASE pitzdaq OWNER pitzdaq;
```
  
  
## Filling DB with the data  
  
```bash
pg_restore -U pitzdaq -d pitzdaq backup.sql
```
  
We will keep our backups in the DCache
