SELECT Source_System,
       COUNT(*) AS rows,
       SUM(CASE WHEN Supervisory_Expense_Reserve <> 0 THEN 1 ELSE 0 END) AS rows_with_sup
FROM sandbox_rock_prod.rock.rock
GROUP BY 1
ORDER BY 1
