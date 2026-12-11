"SELECT ce.Claim_Examiner_Id,
        coalesce(concat_ws(' ', coalesce(nullif(trim(hr.PREF_FIRST_NAME),''), hr.FIRST_NAME), hr.LAST_NAME),
                 ce.Claim_Examiner_Code) AS Claim_Examiner_Name,
        ce.Claim_Examiner_Code,
        trim(ce.Claim_Examiner_Code) AS CE_Person_Code,
        ce.Supervisor_Name,
        ce.Claim_Handling_Location_Name
 FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner ce
 LEFT JOIN (
   SELECT trim(EMPLID) AS emplid, FIRST_NAME, PREF_FIRST_NAME, LAST_NAME
   FROM edl_raw.dw_hrprd_dbo.ps_m_if_pers_vw_dly
   QUALIFY ROW_NUMBER() OVER (PARTITION BY trim(EMPLID) ORDER BY LAST_NAME) = 1
 ) hr ON hr.emplid = trim(ce.Claim_Examiner_Code)
 WHERE ce.Current_Row_Indicator = 'Y'",
