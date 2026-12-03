SELECT
  table_name,
  COUNT(1) AS column_count,
  concat_ws(', ',
    transform(
      sort_array(collect_list(struct(ordinal_position, column_name))),
      x -> x.column_name)) AS columns
FROM edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo_current'
  AND column_name NOT IN (
    'Valid_From_Date','Valid_To_Date','Create_Date','Current_Row_Indicator',
    'Deleted_Row_Indicator','Population_Info_Id',
    'Population_Info_External_Source_Code_Id','External_Reference_Text',
    'Claim_Center_DW_Indicator_Code')
GROUP BY table_name
ORDER BY table_name;
