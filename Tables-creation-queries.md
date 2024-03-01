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