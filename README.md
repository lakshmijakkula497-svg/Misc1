BEGIN
  DECLARE kw      STRING DEFAULT 'A&H Claims';          -- value from the ROCK dropdown
  DECLARE tbl_rx  STRING DEFAULT '^dim_';               -- which tables to search
  DECLARE excl_rx STRING DEFAULT 'base|history|log';    -- tables to skip ('' = skip none)
  DECLARE col_rx  STRING DEFAULT 'name|desc|text|code'; -- which columns to check
  DECLARE found   STRING;
  DECLARE hits    STRING DEFAULT '';

  FOR t AS
    SELECT table_name,
           concat('SELECT concat_ws(\',\', ',
                  concat_ws(', ', collect_list(
                    concat('max(CASE WHEN lower(`', column_name, '`) LIKE :p THEN \'',
                           column_name, '\' END)'))),
                  ') FROM sttst6_edl.shadow_edw_dbo.`', table_name, '`') AS q
    FROM sttst6_edl.information_schema.columns
    WHERE table_schema = 'shadow_edw_dbo'
      AND data_type = 'STRING'
      AND table_name RLIKE tbl_rx
      AND (excl_rx = '' OR NOT table_name RLIKE excl_rx)
      AND lower(column_name) RLIKE col_rx
    GROUP BY table_name
  DO
    EXECUTE IMMEDIATE t.q INTO found USING lower('%' || kw || '%') AS p;
    IF found IS NOT NULL AND found != '' THEN
      SET hits = hits || t.table_name || ': ' || found || ';';
    END IF;
  END FOR;

  SELECT explode(filter(split(hits, ';'), x -> x != '')) AS matches;
END;




SELECT COUNT(DISTINCT table_name) AS tables_to_scan
FROM sttst6_edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo'
  AND data_type = 'STRING'
  AND table_name RLIKE '^dim_'
  AND NOT table_name RLIKE 'base|history|log'
  AND lower(column_name) RLIKE 'name|desc|text|code'



    SELECT table_name,
           concat(
             'SELECT concat_ws(', char(39), ',', char(39), ', ',
             concat_ws(', ', collect_list(
               concat('max(CASE WHEN lower(`', column_name, '`) LIKE :p THEN ',
                      char(39), column_name, char(39), ' END)')
             )),
             ') FROM sttst6_edl.shadow_edw_dbo.`', table_name, '`'
           ) AS q
