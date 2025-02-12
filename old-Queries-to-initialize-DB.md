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
  
-- Create trigger functions and trigger   
  
-- Function to prevent unwanted insertion    
CREATE OR REPLACE FUNCTION check_row_count_in_insert() 
RETURNS TRIGGER AS $$ 
DECLARE
    max_rows INT; 
    table_name TEXT; 
    row_count INT; 
BEGIN 
    max_rows := TG_ARGV[0]::INT; -- Convert first argument to integer 
    table_name := TG_ARGV[1]::TEXT; -- Convert second argument to text 
 
    -- Using EXECUTE for dynamic SQL. Be cautious to avoid SQL injection.  
    EXECUTE format('SELECT COUNT(*) FROM %I', table_name) INTO row_count;  
  
    IF row_count >= max_rows THEN  
        RAISE EXCEPTION 'Table can only contain up to % rows', max_rows;  
    END IF;  
  
    RETURN NEW;  
END;  
$$ LANGUAGE plpgsql;
  
-- Function to prevent unwanted deletion    
CREATE OR REPLACE FUNCTION check_row_count_in_delete()  
RETURNS TRIGGER AS $$  
DECLARE  
    min_rows INT;  
    table_name TEXT;  
    row_count INT;  
BEGIN  
    min_rows := TG_ARGV[0]::INT; -- Convert first argument to integer  
    table_name := TG_ARGV[1]::TEXT; -- Convert second argument to text  
  
    -- Using EXECUTE for dynamic SQL. Be cautious to avoid SQL injection.  
    EXECUTE format('SELECT COUNT(*) FROM %I', table_name) INTO row_count;  
  
    IF row_count <= min_rows THEN  
        RAISE EXCEPTION 'Table can only contain minimum % rows', min_rows;  
    END IF;  
  
    RETURN NEW;  
END;  
$$ LANGUAGE plpgsql;

-- Function to prevent data_part time interval overlap 
-- see: https://github.com/desyrelated/public/wiki/Some-tries#check-epoch-partly---only-file 
CREATE OR REPLACE FUNCTION check_epoch_overlap()                                                                                                                            
RETURNS TRIGGER AS $$
DECLARE
  data_file_possible_start BIGINT;
  data_file_possible_end BIGINT;
BEGIN
  -- Check for possible_start and possible_end constraints in the corresponding data_file
  SELECT possible_start, possible_end 
  INTO data_file_possible_start, data_file_possible_end
  FROM data_file
  WHERE id = NEW.file_id;

  IF data_file_possible_start IS NOT NULL AND NEW.first_epoch_second < data_file_possible_start THEN
    RAISE EXCEPTION 'data_part.first_epoch_second (%s) must be greater than or equal to data_file.possible_start (%s)', NEW.first_epoch_second, data_file_possible_start;
  END IF;

  IF data_file_possible_end IS NOT NULL AND NEW.last_epoch_second > data_file_possible_end THEN
    RAISE EXCEPTION 'data_part.last_epoch_second (%s) must be less than or equal to data_file.possible_end (%s)', NEW.last_epoch_second, data_file_possible_end;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- function to retrieve overlap or insert if there is no overlap
CREATE OR REPLACE FUNCTION insert_or_return_overlapped_data_part(
  a_entry_id INT,
  a_file_id INT,
  a_first_ev_num BIGINT,
  a_last_ev_num BIGINT,
  a_first_epoch_second BIGINT,
  a_last_epoch_second BIGINT
) RETURNS TABLE (
  first_epoch_second BIGINT,
  last_epoch_second BIGINT
) AS $$
BEGIN
  RETURN QUERY SELECT dp.first_epoch_second, dp.last_epoch_second
    FROM data_part dp
    WHERE 
      dp.entry_id = a_entry_id AND
      dp.last_epoch_second > a_first_epoch_second AND
      dp.first_epoch_second < a_last_epoch_second
    LIMIT 1;
  
  IF NOT FOUND THEN
    INSERT INTO data_part(entry_id, file_id, first_event_number, last_event_number, first_epoch_second, last_epoch_second) 
    VALUES(a_entry_id, a_file_id, a_first_ev_num, a_last_ev_num, a_first_epoch_second, a_last_epoch_second);
  END IF;
END;
$$ LANGUAGE plpgsql;


CREATE OR REPLACE FUNCTION get_data_part_ids(
    entry_name VARCHAR,
    start_time BIGINT,
    end_time BIGINT
)
RETURNS SETOF INTEGER AS -- Adjusted to SETOF INTEGER to match the column type
$$
BEGIN
    RETURN QUERY
    SELECT data_part.id
    FROM data_part
    JOIN entry ON entry.id = data_part.entry_id
    WHERE entry.name = entry_name
      AND data_part.last_epoch_second >= start_time
      AND data_part.first_epoch_second <= end_time;
END;
$$
LANGUAGE plpgsql;


CREATE OR REPLACE FUNCTION get_files_paths(
    entry_name VARCHAR,
    start_time BIGINT,
    end_time BIGINT
)
RETURNS SETOF TEXT AS
$$
BEGIN
    RETURN QUERY
    SELECT data_file.path
    FROM data_file
    JOIN data_part ON data_part.file_id = data_file.id
    JOIN entry ON entry.id = data_part.entry_id
    WHERE entry.name = entry_name
      AND data_part.last_epoch_second >= start_time
      AND data_part.first_epoch_second <= end_time;
END;
$$
LANGUAGE plpgsql;


CREATE TRIGGER check_epoch_overlap_trigger
BEFORE INSERT OR UPDATE ON data_part
FOR EACH ROW EXECUTE FUNCTION check_epoch_overlap();

  
-- Create trigger to limit deletion from collector_type    
CREATE TRIGGER trigger_check_row_count_during_deletion_from_collector_type 
BEFORE DELETE ON collector_type 
FOR EACH ROW EXECUTE PROCEDURE check_row_count_in_delete(3, 'collector_type');

-- Create a trigger to prevent overlap in the time interval of data_part    
CREATE TRIGGER trigger_check_time_overlap_data_part 
BEFORE INSERT OR UPDATE ON data_part 
FOR EACH ROW EXECUTE FUNCTION check_epoch_overlap();

```