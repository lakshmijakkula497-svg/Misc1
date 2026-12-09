SELECT count(*) AS examiners,
       count(a.EMPLID) AS code_eq_emplid,
       count(b.EMPLID) AS code_eq_workday,
       count(c.EMPLID) AS extref_eq_emplid,
       count(d.EMPLID) AS extref_eq_workday
FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner ce
LEFT JOIN edl_raw.dw_hrprd_dbo.ps_m_if_pers_vw_dly a ON a.EMPLID          = trim(ce.Claim_Examiner_Code)
LEFT JOIN edl_raw.dw_hrprd_dbo.ps_m_if_pers_vw_dly b ON lower(b.WORKDAY_USER_ID) = lower(trim(ce.Claim_Examiner_Code))
LEFT JOIN edl_raw.dw_hrprd_dbo.ps_m_if_pers_vw_dly c ON c.EMPLID          = trim(ce.External_Reference_Text)
LEFT JOIN edl_raw.dw_hrprd_dbo.ps_m_if_pers_vw_dly d ON lower(d.WORKDAY_USER_ID) = lower(trim(ce.External_Reference_Text))
WHERE ce.Current_Row_Indicator = 'Y';
