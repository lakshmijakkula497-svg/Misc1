EVALUATE
TOPN(
    10,
    SUMMARIZECOLUMNS(
        'Rock'[Claim Number],
        'Rock'[Source System],
        'Rock'[Risk State],
        "Total Incurred", SUM( 'Rock'[Total Incurred] )
    ),
    [Total Incurred], DESC
)


SELECT DISTINCT fld.Claim_Folder_Number_Text AS claim_number,
       ca.Predominant_Legacy_Risk_State_Code AS risk_state
FROM edl.edw_dbo.dim_claim_feature_base feat
JOIN edl.edw_dbo.dim_claim_folder_base fld
  ON feat.Claim_Folder_Claim_Id = fld.Claim_Folder_Id AND fld.Current_Row_Indicator = 'Y'
LEFT JOIN edl.edw_dbo.dim_commercial_agreement_base ca
  ON feat.CAC_Agreement_Version_Id = ca.CAC_Agreement_Version_Id AND ca.Current_Row_Indicator = 'Y'
WHERE feat.Current_Row_Indicator = 'Y'
  AND fld.Claim_Folder_Number_Text IN ('CLAIM1','CLAIM2')
ORDER BY 1;




WITH feat AS (
  SELECT feat.Claim_Feature_Claim_Id, fld.Claim_Folder_Number_Text AS claim_number
  FROM edl.edw_dbo.dim_claim_feature_base feat
  JOIN edl.edw_dbo.dim_claim_folder_base fld
    ON feat.Claim_Folder_Claim_Id = fld.Claim_Folder_Id AND fld.Current_Row_Indicator = 'Y'
  WHERE feat.Current_Row_Indicator = 'Y'
    AND fld.Claim_Folder_Number_Text IN ('CLAIM1','CLAIM2')
),
paid AS (
  SELECT Claim_Feature_Claim_Id,
         SUM(Payment_Amount)   AS payment_amount,
         SUM(Loss_Paid_Amount) AS loss_paid
  FROM edl.edw_dbo.fact_claim_feature_payment_log
  WHERE Claim_Feature_Claim_Id IN (SELECT Claim_Feature_Claim_Id FROM feat)
  GROUP BY 1
),
res AS (
  SELECT Claim_Feature_Claim_Id,
         SUM(Reserve_Amount)           AS reserve_amount,
         SUM(Case_Loss_Reserve_Amount) AS case_loss_reserve
  FROM edl.edw_dbo.fact_claim_feature_reserve_log
  WHERE Claim_Feature_Claim_Id IN (SELECT Claim_Feature_Claim_Id FROM feat)
  GROUP BY 1
)
SELECT f.claim_number,
       SUM(p.payment_amount)    AS payment_amount,
       SUM(p.loss_paid)         AS loss_paid,
       SUM(r.reserve_amount)    AS reserve_amount,
       SUM(r.case_loss_reserve) AS case_loss_reserve,
       SUM(COALESCE(p.payment_amount,0) + COALESCE(r.reserve_amount,0)) AS v1_payment_plus_reserve,
       SUM(COALESCE(p.loss_paid,0) + COALESCE(r.case_loss_reserve,0))   AS v2_losspaid_plus_caseres
FROM feat f
LEFT JOIN paid p ON f.Claim_Feature_Claim_Id = p.Claim_Feature_Claim_Id
LEFT JOIN res  r ON f.Claim_Feature_Claim_Id = r.Claim_Feature_Claim_Id
GROUP BY 1
ORDER BY 1;
