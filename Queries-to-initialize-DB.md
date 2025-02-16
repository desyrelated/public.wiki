## Introduction  
  
We will create tables, functions and triggers  
  
  
## SQL queries  
  
```sql  

-- creating tables  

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
  type_id INT,
  collector_id INT,
  is_active BOOLEAN NOT NULL,
  collect_address TEXT,
  additional_data TEXT,
  created_at BIGINT,
  expires_at BIGINT,
  FOREIGN KEY (collector_id) REFERENCES collector(id),
  FOREIGN KEY (type_id) REFERENCES data_type(id)
);
  
-- 6. data_file
CREATE TABLE data_file (
  id SERIAL PRIMARY KEY,
  path TEXT UNIQUE NOT NULL,
  creator_collector_id INT,
  possible_start BIGINT,
  possible_end BIGINT,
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
  UNIQUE(entry_id, file_id),  
  FOREIGN KEY (entry_id) REFERENCES entry(id),
  FOREIGN KEY (file_id) REFERENCES data_file(id),
  CHECK (first_epoch_second < last_epoch_second) -- This line enforces needed constraint
  -- to prevent overlapping of regions trigger function will be used
); 

-- 8. index_entry
CREATE TABLE index_entry (
  id SERIAL PRIMARY KEY,
  entry_id INT NOT NULL,
  index_txt TEXT NOT NULL,
  first_event_number BIGINT,
  last_event_number BIGINT,
  first_epoch_second BIGINT,
  last_epoch_second BIGINT,
  FOREIGN KEY (entry_id) REFERENCES entry(id),
  UNIQUE(entry_id, index)
); 

-- 9. index_data_file
CREATE TABLE index_data_file (
  id SERIAL PRIMARY KEY,
  data_file_id INT NOT NULL,
  index_txt TEXT NOT NULL,
  FOREIGN KEY (data_file_id) REFERENCES data_file(id),
  UNIQUE(data_file_id, index)
);

-- 10. index_data_part
CREATE TABLE index_data_part (
  id SERIAL PRIMARY KEY,
  data_part_id INT NOT NULL,
  index_txt TEXT NOT NULL,
  FOREIGN KEY (data_part_id) REFERENCES data_part(id),
  UNIQUE(data_part_id, index)
);

-- 11. index_time_event_interval
CREATE TABLE index_time_event_interval (
  id SERIAL PRIMARY KEY,
  index_txt TEXT UNIQUE NOT NULL,
  first_event_number BIGINT,
  last_event_number BIGINT,
  first_epoch_second BIGINT,
  last_epoch_second BIGINT,
  CHECK (
    first_event_number IS NOT NULL OR
    last_event_number IS NOT NULL OR
    first_epoch_second IS NOT NULL OR
    last_epoch_second IS NOT NULL
  )
);

CREATE TABLE index_any (
  id SERIAL PRIMARY KEY,
  index_txt TEXT UNIQUE NOT NULL, 
  any_data BYTEA NOT NULL,
  created_at BIGINT NOT NULL DEFAULT EXTRACT(EPOCH FROM now())::BIGINT,

  UNIQUE(any_data, index_txt, created_at) 
);
  
-- Skip creating trigger functions and trigger  


-- creating triggers
-- BRIN indexes for fast range scanning
CREATE INDEX data_part_first_epoch_brin ON data_part USING BRIN (first_epoch_second);
CREATE INDEX data_part_last_epoch_brin ON data_part USING BRIN (last_epoch_second);

-- B-Tree indexes for fast lookups & sorting
CREATE INDEX data_part_first_epoch_btree ON data_part (first_epoch_second);
CREATE INDEX data_part_last_epoch_btree ON data_part (last_epoch_second);

-- Index to optimize `pg_repack` ordering
CREATE INDEX data_part_repack_order ON data_part (first_epoch_second, last_epoch_second);

-- composite index
CREATE INDEX data_part_entry_time_interval_idx 
ON data_part (entry_id, first_epoch_second, last_epoch_second);

-- Entry name indexing
CREATE INDEX entry_name_hash ON entry USING HASH (name); 
  
```