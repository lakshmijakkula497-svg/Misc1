SELECT Claim_Folder_Number_Text, Converted_Claim_Folder_Number, External_Reference_Text, External_Source_Code_Id
FROM edl.edw_dbo.dim_claim_folder_base
WHERE Current_Row_Indicator = 'Y' AND Claim_Folder_Number_Text LIKE '%||%'
LIMIT 20;




SELECT 'feature_base' AS src, COUNT(*) - COUNT(DISTINCT Claim_Feature_Claim_Id) AS extra_rows
FROM edl.edw_dbo.dim_claim_feature_base WHERE Current_Row_Indicator = 'Y'
UNION ALL
SELECT 'folder_base', COUNT(*) - COUNT(DISTINCT Claim_Folder_Id)
FROM edl.edw_dbo.dim_claim_folder_base WHERE Current_Row_Indicator = 'Y'
UNION ALL
SELECT 'external_source', COUNT(*) - COUNT(DISTINCT External_Source_Code_Id)
FROM edl.edw_dbo.dim_external_source
UNION ALL
SELECT 'claim_type', COUNT(*) - COUNT(DISTINCT Claim_Type_Id)
FROM edl.edw_dbo.dim_claim_type
UNION ALL
SELECT 'cause_of_loss', COUNT(*) - COUNT(DISTINCT Claim_Cause_Of_Loss_Id)
FROM edl.edw_dbo.dim_claim_cause_of_loss
UNION ALL
SELECT 'exposure_type', COUNT(*) - COUNT(DISTINCT Claim_Exposure_Type_Id)
FROM edl.edw_dbo.dim_claim_exposure_type
UNION ALL
SELECT 'coverage_component', COUNT(*) - COUNT(DISTINCT COVC_Agreement_Version_Id)
FROM edl.edw_dbo.dim_coverage_component_base WHERE Current_Row_Indicator = 'Y';
