I have a target table named **Rock**.

I do not have access to the ETL notebooks or transformation logic that populate this table. However, I know that all columns in the Rock table originate from a known list of upstream source tables.

The table names follow this naming convention:

catalog.schema_name.table_name

I have access only to the metadata (table definitions, column names, data types, and column descriptions where available) for:

1. The Rock table
2. A list of upstream source tables that potentially contribute data to Rock

Your task is to generate Databricks SQL or PySpark code that:

- Reads the metadata of the Rock table.
- Reads the metadata of all upstream tables that I provide.
- Analyzes column names, descriptions, data types, and other available metadata.
- Identifies the most likely source column for each column in the Rock table.
- Uses exact matches first, then metadata-based similarity matching when exact matches are not available.
- Produces a data lineage mapping dataset.

The output should contain the following columns:

| Rock Table Column | Source Table | Source Column | Match Type | Source Column Description |
|------------------|--------------|---------------|------------|--------------------------|
| customer_id | catalog.schema.customer | customer_id | Exact Name Match | Unique customer identifier |
| product_code | catalog.schema.product | product_code | Exact Name Match | Product code |
| customer_name | catalog.schema.customer | cust_name | Description Similarity | Customer full name |

Requirements:
- Query metadata from Unity Catalog INFORMATION_SCHEMA views wherever possible.
- Include column comments/descriptions when available.
- Return all potential matches with a confidence score.
- Rank the best match for each Rock column.
- Generate the final result as a Spark DataFrame and optionally persist it as a table.
- Make the solution scalable to hundreds of upstream tables.

I will provide:
1. The fully qualified name of the Rock table.
2. A list of fully qualified upstream tables.

Generate the complete Databricks SQL or PySpark solution.
