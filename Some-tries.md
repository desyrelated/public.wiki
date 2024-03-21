## Check epoch partly - only file

```sql  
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
```  
  
  
## Check epoch partly - only other data_part    
  
```sql
CREATE OR REPLACE FUNCTION check_epoch_overlap()                                                                                                                            
RETURNS TRIGGER AS $$
DECLARE
  conflicting_entry_id INT;
  conflicting_first_epoch_second BIGINT;
  conflicting_last_epoch_second BIGINT;
BEGIN
  -- Attempt to find an existing interval that conflicts with the new one
  SELECT entry_id, first_epoch_second, last_epoch_second INTO conflicting_entry_id, conflicting_first_epoch_second, conflicting_last_epoch_second
  FROM data_part
  WHERE 
    (entry_id = NEW.entry_id) AND 
    (last_epoch_second > NEW.first_epoch_second) AND
    (first_epoch_second < NEW.last_epoch_second)
  LIMIT 1;

  -- If a conflicting interval is found, raise an exception with details about the conflict
  IF FOUND THEN
    RAISE EXCEPTION 'Overlapping or adjacent epoch seconds are not allowed for the same entry_id (%). Existing conflicting interval: [% to %]', conflicting_entry_id, conflicting_first_epoch_second, conflicting_last_epoch_second;
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```


## Check epoch complete

```sql  
CREATE OR REPLACE FUNCTION check_epoch_overlap()                                                                                                                            
RETURNS TRIGGER AS $$
DECLARE
  conflicting_entry_id INT;
  conflicting_first_epoch_second BIGINT;
  conflicting_last_epoch_second BIGINT;
  data_file_possible_start BIGINT;
  data_file_possible_end BIGINT;
BEGIN
  -- Attempt to find an existing interval that conflicts with the new one
  SELECT entry_id, first_epoch_second, last_epoch_second 
  INTO conflicting_entry_id, conflicting_first_epoch_second, conflicting_last_epoch_second
  FROM data_part
  WHERE 
    (entry_id = NEW.entry_id) AND 
    (last_epoch_second > NEW.first_epoch_second) AND
    (first_epoch_second < NEW.last_epoch_second)
  LIMIT 1;

  -- If a conflicting interval is found, raise an exception with details about the conflict
  IF FOUND THEN
    RAISE EXCEPTION 'Overlapping or adjacent epoch seconds are not allowed for the same entry_id (%). Existing conflicting interval: [% to %]', conflicting_entry_id, conflicting_first_epoch_second, conflicting_last_epoch_second;
  END IF;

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
```  
  
  
## check overlap and insert    
  
```sql  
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
  -- Try to find an overlapping interval
  SELECT dp.first_epoch_second, dp.last_epoch_second INTO first_epoch_second, last_epoch_second
  FROM data_part dp
  WHERE dp.entry_id = a_entry_id
    AND dp.last_epoch_second > a_first_epoch_second
    AND dp.first_epoch_second < a_last_epoch_second
  LIMIT 1;
  
  IF FOUND THEN
    -- If an overlapping interval is found, return it
    RETURN NEXT;
    -- If function ends after RETURN NEXT, it returns the found interval
  ELSE
    -- If no overlap, insert the new record
    INSERT INTO data_part(entry_id, file_id, first_event_number, last_event_number, first_epoch_second, last_epoch_second) 
    VALUES(a_entry_id, a_file_id, a_first_ev_num, a_last_ev_num, a_first_epoch_second, a_last_epoch_second);
    -- Do not use RETURN NEXT; so no row is returned, indicating an insertion was done
  END IF;
  -- The function implicitly returns without returning a row if the insertion occurs
END;
$$ LANGUAGE plpgsql;
```  