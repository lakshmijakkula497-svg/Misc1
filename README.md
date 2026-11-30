-- 1) Which source systems exist in EDW, and how many claims each
SELECT src.External_Source_Name, COUNT(*) AS claim_folders
FROM edl.edw_dbo.dim_claim_folder_base fld
LEFT JOIN edl.edw_dbo.dim_external_source src
  ON fld.External_Source_Code_Id = src.External_Source_Code_Id
WHERE fld.Current_Row_Indicator = 'Y'
GROUP BY 1
ORDER BY 2 DESC;
