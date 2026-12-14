SELECT ss.Claim_Folder_Substatus_Code, ss.Claim_Folder_Substatus_Name,
       COUNT(*) AS claims
FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_status_history h
LEFT JOIN sttst6_edl.shadow_edw_dbo.dim_claim_folder_substatus ss
  ON ss.Claim_Folder_Substatus_Id = h.Claim_Folder_Substatus_Id
WHERE h.Current_Row_Indicator = 'Y'
GROUP BY 1, 2
ORDER BY claims DESC



SELECT table_name, column_name
FROM sttst6_edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo'
  AND column_name ILIKE '%outcome%'
