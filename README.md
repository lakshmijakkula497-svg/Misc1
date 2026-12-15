SELECT Source_System, Legal_Entity, COUNT(*) AS rows
FROM sandbox_rock_prod.rock.rock
GROUP BY 1, 2
ORDER BY 1, rows DESC
