"SELECT Claim_Examiner_Id,
        coalesce(nullif(trim(Claim_Examiner_Name), ''), Claim_Examiner_Code) AS Claim_Examiner_Name,
        Claim_Examiner_Code,
        trim(Claim_Examiner_Code) AS CE_Person_Code,
        Supervisor_Code,
        Supervisor_Name,
        Claim_Handling_Location_Name
 FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner_sd
 WHERE Current_Row_Indicator = 'Y'",
