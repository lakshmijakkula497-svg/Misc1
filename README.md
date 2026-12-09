SELECT Claim_Examiner_Code, External_Reference_Text, Claim_Examiner_Name
FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
WHERE Current_Row_Indicator = 'Y' LIMIT 10;


SELECT EMPLID, length(EMPLID) AS len, FIRST_NAME, LAST_NAME, SUPERVISOR_ID
FROM edl_raw.dw_hrprd_dbo.ps_m_if_pers_vw_dly LIMIT 10;
