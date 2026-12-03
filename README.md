SELECT
  c.table_name,
  t.table_type,
  COUNT(1) AS column_count,
  concat_ws(', ',
    transform(
      sort_array(collect_list(struct(c.ordinal_position, c.column_name))),
      x -> x.column_name)) AS columns
FROM edl.information_schema.columns c
JOIN edl.information_schema.tables t
  ON  t.table_schema = c.table_schema
  AND t.table_name   = c.table_name
WHERE c.table_schema = 'shadow_edw_dbo'
  AND c.table_name NOT IN (
        SELECT table_name
        FROM edl.information_schema.tables
        WHERE table_schema = 'shadow_edw_dbo_current')
  AND c.column_name NOT IN (
    'Valid_From_Date','Valid_To_Date','Create_Date','Current_Row_Indicator',
    'Deleted_Row_Indicator','Population_Info_Id',
    'Population_Info_External_Source_Code_Id','External_Reference_Text',
    'Claim_Center_DW_Indicator_Code')
GROUP BY c.table_name, t.table_type
ORDER BY t.table_type, c.table_name;
