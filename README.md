SELECT f.Claim_Folder_Number_Text, f.Claim_Folder_Id, h.Primary_Claim_Examiner_Id
FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_base f
LEFT JOIN sttst6_edl.shadow_edw_dbo.dim_claim_folder_primary_examiner_history h
  ON h.Claim_Folder_Claim_Id = f.Claim_Folder_Id
 AND h.Current_Row_Indicator = 'Y'
WHERE f.Current_Row_Indicator = 'Y'
  AND f.Claim_Folder_Number_Text IN ('000-10-051895','000-10-052348','000-10-052442','000-10-052622');
