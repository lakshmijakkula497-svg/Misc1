BEGIN
  DECLARE kw      STRING DEFAULT 'a&h claims|billing and collections|assurance ne underw|^companion$|mkl - opioid|intransit|fid. agreement|^closedintegrated$|^commuted$|closed-opened in err|^accident and health -|^0004ah$|^0003j$|000 per horse';
  DECLARE tbl_rx  STRING DEFAULT '^dim_';
  DECLARE excl_rx STRING DEFAULT 'history|log';
  DECLARE col_rx  STRING DEFAULT 'name|desc|text|code|status|flag|type|ind';
  DECLARE found   STRING;
  DECLARE hits    STRING DEFAULT '';
  FOR t AS
    SELECT table_name,
           concat('SELECT concat_ws(', char(39), ' ## ', char(39), ', ',
             concat_ws(', ', collect_list(
               concat('max(CASE WHEN lower(`', column_name, '`) RLIKE :p THEN concat(',
                      char(39), column_name, ' = ', char(39), ', `', column_name, '`) END)'))),
             ') FROM sttst6_edl.shadow_edw_dbo.`', table_name, '`') AS q
    FROM sttst6_edl.information_schema.columns
    WHERE table_schema = 'shadow_edw_dbo' AND data_type = 'STRING'
      AND table_name RLIKE tbl_rx
      AND (excl_rx = '' OR NOT table_name RLIKE excl_rx)
      AND lower(column_name) RLIKE col_rx
    GROUP BY table_name
  DO
    EXECUTE IMMEDIATE t.q INTO found USING lower(kw) AS p;
    IF found IS NOT NULL AND found != '' THEN
      SET hits = hits || t.table_name || ': ' || found || '~~';
    END IF;
  END FOR;
  SELECT explode(filter(split(hits, '~~'), x -> x != '')) AS matches;
END;
