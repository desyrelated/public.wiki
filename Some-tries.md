```sql  
CREATE OR REPLACE FUNCTION insert_or_return_conflicting_data_part()
RETURNS TRIGGER AS $$
DECLARE
  conflicting_data RECORD;
BEGIN
  SELECT INTO conflicting_data file_id, first_epoch_second, last_epoch_second
    FROM data_part
    WHERE entry_id = NEW.entry_id AND
          (last_epoch_second > NEW.first_epoch_second) AND
          (first_epoch_second < NEW.last_epoch_second)
    LIMIT 1;
  -- check if from trigger
  IF TG_OP IS NOT NULL THEN
    IF conflicting_data IS NOT NULL THEN 
      -- If called from a trigger, raise an exception for overlapping intervals
      RAISE EXCEPTION 'Overlapping interval: file_id=%, first_epoch_second=%, last_epoch_second=%',
      conflicting_data.file_id, conflicting_data.first_epoch_second, conflicting_data.last_epoch_second;
    END IF;
  ELSE    -- else for `IF TG_OP IS NOT NULL THEN`
    RETURN conflicting_data;
  END IF; -- end for `IF TG_OP IS NOT NULL THEN`
END  -- end for the function
$$ LANGUAGE plpgsql;
```  