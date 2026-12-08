BEGIN
  DECLARE kw   STRING DEFAULT 'A&H Claims';   -- change this
  DECLARE cnt  INT    DEFAULT 0;
  DECLARE hits STRING DEFAULT '';

  FOR c AS
    SELECT table_name, column_name
    FROM sttst6_edl.information_schema.columns
    WHERE table_schema = 'shadow_edw_dbo'
      AND data_type = 'STRING'
      AND table_name LIKE 'dim%'
      AND table_name NOT LIKE '%base%'
      AND table_name NOT LIKE '%history%'
      AND table_name NOT LIKE '%log%'
  DO
    EXECUTE IMMEDIATE
      'SELECT COUNT(*) FROM (SELECT 1 FROM sttst6_edl.shadow_edw_dbo.`' || c.table_name ||
      '` WHERE lower(`' || c.column_name || '`) LIKE ? LIMIT 1)'
      INTO cnt USING lower('%' || kw || '%');
    IF cnt > 0 THEN
      SET hits = hits || c.table_name || '.' || c.column_name || ';';
    END IF;
  END FOR;

  SELECT explode(filter(split(hits, ';'), x -> x != '')) AS table_dot_column;
END;
