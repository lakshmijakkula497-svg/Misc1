SELECT count(*) AS examiners,
       count(e.EMPLID) AS matched
FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner ce
LEFT JOIN edl_raw.dw_hrprd_dbo.ps_m_if_pers_vw_dly e
       ON trim(e.EMPLID) = trim(ce.Claim_Examiner_Code)
WHERE ce.Current_Row_Indicator = 'Y';
