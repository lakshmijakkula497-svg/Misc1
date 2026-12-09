SELECT DISTINCT trim(EMPLID) AS emplid, FIRST_NAME, PREF_FIRST_NAME, LAST_NAME, M_DEPARTMENT
FROM edl_raw.dw_hrprd_historical.ps_m_if_pers_vw_dly
WHERE lower(LAST_NAME) LIKE '%emery%';
