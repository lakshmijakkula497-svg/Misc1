WITH c(t, col) AS (VALUES
 ('dim_claim_folder_base','Claim_Folder_Open_Date'), ('dim_claim_folder_base','Claim_Folder_Closed_Date'),
 ('dim_claim_folder_base','Claim_Folder_Re_Open_Date'), ('dim_claim_folder_base','Date_Of_Loss'),
 ('dim_claim_folder_base','Loss_Location_Legacy_State_Code'), ('dim_claim_folder_base','Claim_Folder_Status_Id'),
 ('dim_claim_folder_base','Master_Companion_Indicator'), ('dim_claim_folder_base','Loss_Type_Id'),
 ('dim_claim_folder_base','Claim_Folder_Description_Text'), ('dim_claim_folder_base','Primary_Contributing_Factor_Text'),
 ('dim_claim_folder_base','Secondary_Contributing_Factor_Text'), ('dim_claim_folder_base','Internal_Legal_Entity_Id'),
 ('dim_claim_folder_status','Claim_Folder_Status_Name'), ('dim_claim_examiner','Department_Name'),
 ('dim_claim_examiner','Active_Indicator'), ('dim_claim_folder_primary_examiner','Claim_Examiner_Id'),
 ('dim_event','Event_Name'), ('dim_claim_folder_event','Event_Id'),
 ('dim_claim_folder_litigation','Litigation_Start_Date'), ('dim_external_source','External_Source_Name'),
 ('dim_claim_feature_base','External_Source_Code_Id'), ('dim_claim_feature_base','Claim_Feature_Status_Id'),
 ('dim_claim_feature_base','LIOC_Agreement_Version_Id'), ('dim_claim_feature_base','Product_Line1_Id'),
 ('dim_claim_feature_base','Product_Line2_Id'), ('dim_claim_exposure_type','Claim_Exposure_Type_Name'),
 ('dim_coverage_component_base','LIOC_Agreement_Version_Id')
)
SELECT c.t AS table_name, c.col AS column_name,
       CASE WHEN e.column_name IS NULL THEN 'N' ELSE 'Y' END AS exists
FROM c
LEFT JOIN edl.information_schema.columns e
  ON e.table_schema = 'edw_dbo' AND lower(e.table_name) = lower(c.t) AND lower(e.column_name) = lower(c.col)
ORDER BY exists, table_name;
