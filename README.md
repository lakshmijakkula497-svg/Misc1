"SELECT Claim_Examiner_Id, Claim_Examiner_Name, Claim_Examiner_Code,
        trim(Claim_Examiner_Code) AS CE_Person_Code,
        Supervisor_Name, Claim_Handling_Location_Name
 FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
 WHERE Current_Row_Indicator = 'Y'",
