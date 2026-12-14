SELECT Claim_Folder_Id, Claim_Folder_Number_Text, Current_Row_Indicator
FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_base
WHERE Claim_Folder_Number_Text LIKE '%20C7282%'
   OR Claim_Folder_Number_Text LIKE '%22C1103%'
   OR Claim_Folder_Number_Text LIKE '%20C4449%'
   OR External_Reference_Text LIKE '%20C7282%'
