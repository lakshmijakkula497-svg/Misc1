SELECT Source_System, COUNT(DISTINCT Claim_Number) AS claims, COUNT(*) AS rows
FROM sandbox_rock_prod.rock.rock
WHERE Claim_Status_Conformed = 'VOID'
  AND Source_System IN ('ICON','PRIMIS','PROFIT')
GROUP BY 1
