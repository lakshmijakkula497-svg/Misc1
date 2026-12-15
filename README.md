SELECT Claim_Number, Claim_Feature_Key,
       Loss_Paid, Expense_Paid, Loss_Reserves, Expense_Reserves,
       Supervisory_Expense_Reserve, Open_Recovery_Reserve,
       Total_Incurred, Net_Total_Incurred,
       Loss_Paid + Expense_Paid + Loss_Reserves + Expense_Reserves AS calc_incurred,
       Total_Incurred - Net_Total_Incurred AS recovery_diff
FROM sandbox_rock_prod.rock.rock
WHERE Source_System IN ('ICON','PRIMIS')
  AND Total_Incurred <> 0
LIMIT 20
