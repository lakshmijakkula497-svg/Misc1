WITH f(filter_col) AS (
  VALUES ('Claim_Folder_Open_Date'), ('Claim_Folder_Closed_Date'), ('Accident_Date'),
         ('Claim_Examiner_Department'), ('Source_System'), ('Claim_Number'),
         ('Claim_Type'), ('Claim_Status'), ('Claim_Feature_Status'),
         ('Master_Companion'), ('Policy_Rewrite'), ('Active_Claim'),
         ('Legal_Entity'), ('Cat_Event_Name'), ('Examiner_Is_Active'),
         ('Accident_State'), ('Loss_Type'), ('Loss_Description'),
         ('Cause_Of_Loss'), ('Exposure_Code'), ('Coverage_Description'),
         ('Risk_State'), ('Coverage_Code'), ('Class_Code'), ('Class_Description'),
         ('Litigation'), ('Void'), ('Primary_Contributing'), ('Secondary_Contributing'),
         ('Product_Line')
)
SELECT f.filter_col, e.table_name, e.column_name, e.data_type
FROM f
LEFT JOIN edl.information_schema.columns e
  ON e.table_schema = 'edw_dbo'
 AND lower(replace(e.column_name, '_', '')) LIKE concat('%', lower(replace(f.filter_col, '_', '')), '%')
ORDER BY f.filter_col, e.table_name;
