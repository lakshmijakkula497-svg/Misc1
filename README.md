WITH rock(claim_number, rock_risk_state, rock_total_incurred) AS (
  VALUES
   ('HU00810','OK',1000.01), ('MK22070779','WI',1381.43), ('C8502CY26F3570','TX',1890.76),
   ('FAR900144795','AR',2508.12), ('MK23063074','AR',3461.43), ('AE12822','PA',4833.01),
   ('20C2793','NC',6567.40), ('OA226237','CA',9854.51), ('MFL900228099','FL',15167.03),
   ('0061397','CA',26395.30), ('ECA900022636','CA',59635.58), ('RD00187P4','MO',52381518.49)
),
feat AS (
  SELECT feat.Claim_Feature_Claim_Id, feat.CAC_Agreement_Version_Id,
         TRIM(fld.Claim_Folder_Number_Text) AS claim_number
  FROM edl.edw_dbo.dim_claim_feature_base feat
  JOIN edl.edw_dbo.dim_claim_folder_base fld
    ON feat.Claim_Folder_Claim_Id = fld.Claim_Folder_Id AND fld.Current_Row_Indicator = 'Y'
  WHERE feat.Current_Row_Indicator = 'Y'
    AND TRIM(fld.Claim_Folder_Number_Text) IN (SELECT claim_number FROM rock)
),
risk AS (
  SELECT f.claim_number,
         concat_ws(', ', collect_set(ca.Predominant_Legacy_Risk_State_Code)) AS edw_risk_state
  FROM feat f
  LEFT JOIN edl.edw_dbo.dim_commercial_agreement_base ca
    ON f.CAC_Agreement_Version_Id = ca.CAC_Agreement_Version_Id AND ca.Current_Row_Indicator = 'Y'
  GROUP BY 1
),
paid AS (
  SELECT Claim_Feature_Claim_Id, SUM(Payment_Amount) AS payment_amount, SUM(Loss_Paid_Amount) AS loss_paid
  FROM edl.edw_dbo.fact_claim_feature_payment_log
  WHERE Claim_Feature_Claim_Id IN (SELECT Claim_Feature_Claim_Id FROM feat)
  GROUP BY 1
),
res AS (
  SELECT Claim_Feature_Claim_Id, SUM(Reserve_Amount) AS reserve_amount, SUM(Case_Loss_Reserve_Amount) AS case_loss_reserve
  FROM edl.edw_dbo.fact_claim_feature_reserve_log
  WHERE Claim_Feature_Claim_Id IN (SELECT Claim_Feature_Claim_Id FROM feat)
  GROUP BY 1
),
amt AS (
  SELECT f.claim_number,
         SUM(p.payment_amount) AS payment_amount, SUM(p.loss_paid) AS loss_paid,
         SUM(r.reserve_amount) AS reserve_amount, SUM(r.case_loss_reserve) AS case_loss_reserve,
         SUM(COALESCE(p.payment_amount,0) + COALESCE(r.reserve_amount,0)) AS v1_payment_plus_reserve,
         SUM(COALESCE(p.loss_paid,0) + COALESCE(r.case_loss_reserve,0))   AS v2_losspaid_plus_caseres
  FROM feat f
  LEFT JOIN paid p ON f.Claim_Feature_Claim_Id = p.Claim_Feature_Claim_Id
  LEFT JOIN res  r ON f.Claim_Feature_Claim_Id = r.Claim_Feature_Claim_Id
  GROUP BY 1
)
SELECT r.claim_number,
       CASE WHEN k.claim_number IS NULL THEN 'NOT FOUND IN EDW' ELSE 'found' END AS edw_status,
       r.rock_risk_state, k.edw_risk_state,
       CASE WHEN k.edw_risk_state = r.rock_risk_state THEN 'Y' ELSE 'N' END AS risk_match,
       r.rock_total_incurred,
       a.payment_amount, a.loss_paid, a.reserve_amount, a.case_loss_reserve,
       a.v1_payment_plus_reserve, a.v2_losspaid_plus_caseres,
       CASE WHEN ABS(a.v1_payment_plus_reserve - r.rock_total_incurred) < 1 THEN 'Y' ELSE 'N' END AS v1_match,
       CASE WHEN ABS(a.v2_losspaid_plus_caseres - r.rock_total_incurred) < 1 THEN 'Y' ELSE 'N' END AS v2_match
FROM rock r
LEFT JOIN risk k ON r.claim_number = k.claim_number
LEFT JOIN amt  a ON r.claim_number = a.claim_number
ORDER BY r.rock_total_incurred;
