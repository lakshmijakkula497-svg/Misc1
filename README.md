SELECT Claim_Status, Claim_Status_Conformed, Claim_Feature_Status,
       COUNT(*) AS rows
FROM sandbox_rock_prod.rock.rock
WHERE Source_System IN ('PRIMIS','PROFIT')
  AND ( Claim_Status_Conformed = 'VOID'
        OR UPPER(Claim_Feature_Status) IN ('V','VOID')
        OR UPPER(Claim_Status) IN ('V','VOID') )
GROUP BY 1, 2, 3
ORDER BY rows DESC
