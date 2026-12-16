SELECT Source_System,
       COUNT(*) AS rows,
       SUM(CASE WHEN Producer_Name IS NOT NULL THEN 1 ELSE 0 END) AS rows_with_producer
FROM sandbox_rock_prod.rock.rock
GROUP BY 1
ORDER BY 1
