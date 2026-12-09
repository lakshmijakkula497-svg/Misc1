SELECT Claim_Examiner_Id, Claim_Examiner_Code, Claim_Examiner_Name, Current_Row_Indicator
FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
WHERE trim(Claim_Examiner_Id)   IN ('T00695', '304795', '316748', '307297')
   OR trim(Claim_Examiner_Code) IN ('T00695', '304795', '316748', '307297');
