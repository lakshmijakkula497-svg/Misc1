SELECT column_name
FROM sandbox_rock_prod.information_schema.columns
WHERE table_schema = 'rock' AND table_name = 'rock'
  AND (column_name ILIKE '%incurred%' OR column_name ILIKE '%paid%' OR column_name ILIKE '%reserve%')
