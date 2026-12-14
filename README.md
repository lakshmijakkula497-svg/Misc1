SELECT fo.Claim_Folder_Number_Text,
       h.Primary_Claim_Examiner_Id,
       h.Current_Row_Indicator,
       h.Effective_To_Date,
       e.Claim_Examiner_Name, e.Claim_Examiner_Code
FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_base fo
JOIN sttst6_edl.shadow_edw_dbo.dim_claim_folder_primary_examiner_history h
  ON h.Claim_Folder_Claim_Id = fo.Claim_Folder_Id
LEFT JOIN sttst6_edl.shadow_edw_dbo.dim_claim_examiner_sd e
  ON e.Claim_Examiner_Id = h.Primary_Claim_Examiner_Id
 AND e.Current_Row_Indicator = 'Y'
WHERE fo.Current_Row_Indicator = 'Y'
  AND (fo.Claim_Folder_Number_Text LIKE '%20C7282%'
    OR fo.Claim_Folder_Number_Text LIKE '%22C1103%'
    OR fo.Claim_Folder_Number_Text LIKE '%20C4449%')
ORDER BY 1, h.Effective_To_Date
