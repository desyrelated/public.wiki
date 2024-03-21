```sql  
CREATE OR REPLACE FUNCTION insert_or_return_conflicting_data_part()
RETURNS TRIGGER AS $$
DECLARE
  conflicting_data RECORD;
BEGIN
  -- Check if function is called from a trigger
  IF TG_OP IS NOT NULL THEN
    -- Trigger logic: Attempt to find a conflicting interval
    SELECT INTO conflicting_data file_id, first_epoch_second, last_epoch_second
    FROM data_part
    WHERE entry_id = NEW.entry_id AND
          (last_epoch_second > NEW.first_epoch_second) AND
          (first_epoch_second < NEW.last_epoch_second)
    LIMIT 1;

    IF FOUND THEN
      -- If called from a trigger, raise an exception for overlapping intervals
      RAISE EXCEPTION 'Overlapping interval: file_id=%, first_epoch_second=%, last_epoch_second=%',
      conflicting_data.file_id, conflicting_data.first_epoch_second, conflicting_data.last_epoch_second;
    END IF;

    RETURN NEW;
  ELSE
    -- Direct call logic: Insert the record or return the conflicting data
    BEGIN
      INSERT INTO data_part(entry_id, file_id, first_event_number, last_event_number, first_epoch_second, last_epoch_second)
      VALUES (NEW.entry_id, NEW.file_id, NEW.first_event_number, NEW.last_event_number, NEW.first_epoch_second, NEW.last_epoch_second);

      RETURN NEW; -- Success, no conflict
    EXCEPTION WHEN others THEN
      -- On failure, find and return the conflicting record
      SELECT INTO conflicting_data file_id, first_epoch_second, last_epoch_second
      FROM data_part
      WHERE entry_id = NEW.entry_id AND
            (last_epoch_second > NEW.first_epoch_second) AND
            (first_epoch_second < NEW.last_epoch_second)
      LIMIT 1;

      -- Use a mechanism (e.g., a session variable, a temporary table) to return this data to the caller
      -- This step depends on how you intend to communicate the conflict back to the caller when not using exceptions

      RETURN NULL; -- Indicate a conflict occurred, adjust as necessary
    END;
  END IF;
END;
$$ LANGUAGE plpgsql;

```  