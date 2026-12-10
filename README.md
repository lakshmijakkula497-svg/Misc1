x
SELECT count(DISTINCT Claim_Folder_Claim_Id) AS folders_T00695
FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_primary_examiner_history
WHERE Primary_Claim_Examiner_Id = 'T00695' AND Current_Row_Indicator = 'Y';

SELECT count(1) AS in_examiner_dim
FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
WHERE trim(Claim_Examiner_Id) = 'T00695';
x
SELECT 'examiner_dim' AS src, count(1) AS found
FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
WHERE trim(Claim_Examiner_Id) IN ('316748','307297')
UNION ALL
SELECT 'HR', count(DISTINCT trim(EMPLID))
FROM edl_raw.dw_hrprd_dbo.ps_m_if_pers_vw_dly
WHERE trim(EMPLID) IN ('316748','307297');
x
SELECT 'payment_log' AS tbl, count(1) AS row_count FROM sttst6_edl.shadow_edw_dbo.fact_claim_feature_payment_log
UNION ALL
SELECT 'reserve_log', count(1) FROM sttst6_edl.shadow_edw_dbo.fact_claim_feature_reserve_log
UNION ALL
SELECT 'features', count(1) FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_base WHERE Current_Row_Indicator = 'Y';
x
SELECT
  (SELECT count(1) FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_base
    WHERE Claim_Folder_Claim_Id = '000-10-051895||15') AS features,
  (SELECT count(1) FROM sttst6_edl.shadow_edw_dbo.fact_claim_feature_reserve_log r
    JOIN sttst6_edl.shadow_edw_dbo.dim_claim_feature_base fb ON fb.Claim_Feature_Claim_Id = r.Claim_Feature_Claim_Id
    WHERE fb.Claim_Folder_Claim_Id = '000-10-051895||15') AS reserve_rows,
  (SELECT count(1) FROM sttst6_edl.shadow_edw_dbo.fact_claim_feature_payment_log p
    JOIN sttst6_edl.shadow_edw_dbo.dim_claim_feature_base fb ON fb.Claim_Feature_Claim_Id = p.Claim_Feature_Claim_Id
    WHERE fb.Claim_Folder_Claim_Id = '000-10-051895||15') AS payment_rows;
