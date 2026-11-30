-- 1) Which source systems exist in EDW, and how many claims each
SELECT src.External_Source_Name, COUNT(*) AS claim_folders
FROM edl.edw_dbo.dim_claim_folder_base fld
LEFT JOIN edl.edw_dbo.dim_external_source src
  ON fld.External_Source_Code_Id = src.External_Source_Code_Id
WHERE fld.Current_Row_Indicator = 'Y'
GROUP BY 1
ORDER BY 2 DESC;



-- 2) Search for the 12 claims in every claim-number-like column, with no joins or filters
SELECT Claim_Folder_Number_Text, Converted_Claim_Folder_Number, External_Reference_Text,
       External_Source_Code_Id, Current_Row_Indicator
FROM edl.edw_dbo.dim_claim_folder_base
WHERE Claim_Folder_Number_Text       RLIKE 'HU00810|MK22070779|C8502CY26F3570|FAR900144795|MK23063074|AE12822|20C2793|A226237|MFL900228099|0061397|ECA900022636|RD00187P4'
   OR Converted_Claim_Folder_Number  RLIKE 'HU00810|MK22070779|C8502CY26F3570|FAR900144795|MK23063074|AE12822|20C2793|A226237|MFL900228099|0061397|ECA900022636|RD00187P4'
   OR External_Reference_Text        RLIKE 'HU00810|MK22070779|C8502CY26F3570|FAR900144795|MK23063074|AE12822|20C2793|A226237|MFL900228099|0061397|ECA900022636|RD00187P4';
