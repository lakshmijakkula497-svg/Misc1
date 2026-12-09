SELECT DISTINCT trim(EMPLID) AS emplid, FIRST_NAME, LAST_NAME, M_DEPARTMENT
FROM edl_raw.dw_hrprd_historical.ps_m_if_pers_vw_dly
WHERE trim(EMPLID) IN ('304795', '316748', '307297', 'T00695');
