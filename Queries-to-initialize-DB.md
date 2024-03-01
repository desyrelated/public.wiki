## Create tables  
  
```sql  
-- 1. data_type   
CREATE TABLE data_type (
  id INT PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  handler TEXT NOT NULL
);
  
-- 2. collector_type   
CREATE TABLE collector_type (
  id INT PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  CHECK (id BETWEEN 1 AND 3)
);
--- insert values to this table  
INSERT INTO collector_type (id, name)
VALUES
  (1, 'udpmulticast'),
  (2, 'zmq_subscription'),
  (3, 'doocs_request_reply');
  
-- 3. host  
CREATE TABLE host (
  id SERIAL PRIMARY KEY,
  name TEXT UNIQUE NOT NULL
);
  
-- 4. collector  
CREATE TABLE collector (
  id SERIAL PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  type_id INT NOT NULL,
  doocs_address TEXT,
  host_id INT NOT NULL,
  FOREIGN KEY (type_id) REFERENCES collector_type(id),
  FOREIGN KEY (host_id) REFERENCES host(id)
);
  
-- 5. entry  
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
  
-- 6. data_file
CREATE TABLE data_file (
  id SERIAL PRIMARY KEY,
  path TEXT UNIQUE NOT NULL,
  creator_collector_id INT,
  file_creation_epoch_sec BIGINT,
  FOREIGN KEY (creator_collector_id) REFERENCES collector(id)
);

-- 7. data_part
CREATE TABLE data_part (
  id SERIAL PRIMARY KEY,
  entry_id INT NOT NULL,
  file_id INT NOT NULL,
  first_event_number BIGINT NOT NULL,
  last_event_number BIGINT NOT NULL,
  first_epoch_second BIGINT NOT NULL,
  last_epoch_second BIGINT NOT NULL,
  number INT,
  UNIQUE(entry_id, file_id),  -- we have other unique pairs also, but let's skip for now
  FOREIGN KEY (entry_id) REFERENCES entry(id),
  FOREIGN KEY (file_id) REFERENCES data_file(id)
);
```