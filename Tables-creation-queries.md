## 1. data_type  
  
```sql
CREATE TABLE data_type (
  id INT PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  handler TEXT NOT NULL
);
```
  
## 2. collector_type  
  
```sql
CREATE TABLE collector_type (
  id INT PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  CHECK (id BETWEEN 1 AND 3)
);
```  
### insert values to this table  
```sql  
INSERT INTO collector_type (id, name)
VALUES
  (1, 'udpmulticast'),
  (2, 'zmq_subscription'),
  (3, 'doocs_request_reply');
```
  
## 3. host  
  
```sql
CREATE TABLE host (
  id SERIAL PRIMARY KEY,
  name TEXT UNIQUE NOT NULL
);
```
  
## 4. collector  
  
```sql
CREATE TABLE collector (
  id SERIAL PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  type_id INT NOT NULL,
  doocs_address TEXT,
  host_id INT NOT NULL,
  FOREIGN KEY (type_id) REFERENCES collector_type(id),
  FOREIGN KEY (host_id) REFERENCES host(id)
);
```
  
## 5. entry  
  
```sql
CREATE TABLE entry (
  id SERIAL PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  collector_id INT NOT NULL,
  is_active BOOLEAN NOT NULL,
  collect_address TEXT,
  created_at BIGINT,
  expires_at BIGINT,
  FOREIGN KEY (collector_id) REFERENCES collector(id)
);
```