Act as a Senior Databricks Data Engineer, PySpark Developer, and Power BI Migration Architect with expertise in Databricks Unity Catalog, Delta Lake, Power Query M, DAX, and Power BI semantic models.

## Objective

I am migrating an existing Power BI project into Databricks.

I have already opened my Power BI project folder in Visual Studio Code. The workspace contains a Power BI Project (.pbip), its associated semantic model and report files, and an empty Jupyter notebook named `powerbitodatabricks.ipynb`.

Your task is to analyze the entire existing Power BI project and populate `powerbitodatabricks.ipynb` with production-quality PySpark and Spark SQL code that recreates the applicable data extraction, transformation, and business logic.

The final notebook must be compatible with Databricks and capable of creating output Delta tables registered in Unity Catalog.

**Do not merely explain how to do this. Inspect the project files and implement the notebook directly.**

## Phase 1: Analyze the Power BI Project

1. Recursively inspect the currently opened VS Code workspace.
2. Identify the .pbip project and its associated semantic model and report folders.
3. Read applicable TMDL, TMSL, JSON, and other readable project definition files.
4. Extract and analyze:
   - Power Query M expressions
   - Data source connections
   - Source tables and queries
   - Data types
   - Filtering conditions
   - Joins and merges
   - Append operations
   - Grouping and aggregations
   - Calculated columns
   - DAX measures
   - Table relationships
   - Query dependencies
   - Date transformations
   - Business calculations
   - Any additional logic relevant to generating the final datasets
5. Identify which transformations depend on other queries or intermediate tables.
6. Document the dependencies and determine the correct processing sequence.

Do not assume that all Power BI logic is contained in the .pbip file itself. Inspect its associated project folders.

## Phase 2: Translate Power BI Logic into Databricks

Convert the applicable Power Query M transformations into equivalent PySpark DataFrame operations or Spark SQL.

Follow these requirements:

1. Preserve the original transformation logic.
2. Maintain the existing business rules.
3. Preserve filtering conditions and aggregation logic.
4. Translate joins using the appropriate join types and conditions.
5. Handle null values and data type conversions correctly.
6. Preserve date and timestamp calculation behavior.
7. Handle duplicate records according to the original Power BI logic.
8. Preserve column names where practical.
9. Use explicit schemas and data types when appropriate.
10. Organize reusable transformation logic into clearly named functions.

For DAX measures and calculated columns:

- Identify which calculations should be materialized into Databricks tables.
- Translate calculations into equivalent PySpark or SQL where their semantics can be faithfully reproduced.
- Preserve filter context and relationship behavior where applicable.
- Document any DAX calculations that cannot be translated without changing their meaning.
- Do not silently replace context-sensitive DAX measures with ordinary aggregations.

Do not invent source tables, columns, relationships, or business rules.

## Phase 3: Build the Databricks Notebook

Populate the existing `powerbitodatabricks.ipynb` file.

Create a valid Jupyter notebook containing organized Markdown documentation and executable Python code cells.

Structure the notebook into these sections:

### Section 1: Notebook Overview
Explain the migration objective, source Power BI project, processing workflow, and expected outputs.

### Section 2: Imports and Configuration
Import required PySpark modules and configure runtime parameters.

### Section 3: Unity Catalog Configuration
Define configurable parameters for:

- Source catalog
- Source schema
- Target catalog
- Target schema
- Source table names
- Output table names

Do not hardcode unverified environment-specific values.

### Section 4: Source Data Loading
Load the required source datasets using Databricks tables or approved enterprise connections.

Use the actual source table names when they can be determined from the Power BI project.

If a source cannot be resolved to an accessible Databricks object, explicitly identify the missing mapping rather than inventing one.

### Section 5: Data Transformation
Implement the extracted Power Query transformation logic using PySpark or Spark SQL.

Separate major transformation stages into logical notebook cells.

### Section 6: Business Logic
Implement applicable calculations, aggregations, joins, and derived fields.

Preserve business logic and data types.

### Section 7: Data Quality Validation
Implement checks for:

- Required columns
- Schema consistency
- Null values
- Duplicate records where uniqueness is expected
- Join cardinality and unexpected row multiplication
- Expected data types
- Business rule consistency
- Record counts at important processing stages

Add reconciliation checks against Power BI outputs where reference data is available.

### Section 8: Unity Catalog Output Tables
Create Delta tables in Unity Catalog using the transformed DataFrames.

Use fully qualified table names:

catalog.schema.table

Prefer Unity Catalog managed Delta tables unless an external table is explicitly required.

Do not overwrite or delete an existing table without an explicit configuration setting authorizing that behavior.

Where appropriate, implement either incremental processing or controlled full refreshes based on the actual source requirements.

### Section 9: Output Validation
Validate that the output tables have been created successfully.

Include:

- Table existence checks
- Row counts
- Schema checks
- Business rule validation
- Sample output queries

### Section 10: Execution Summary
Provide a summary of the generated tables, transformations, unresolved dependencies, and validation results.

## Phase 4: Engineering Standards

Use these standards:

1. Write clean and maintainable PySpark code.
2. Follow modular data engineering practices.
3. Prefer built-in Spark functions rather than unnecessary Python UDFs.
4. Avoid collecting large datasets to the driver.
5. Use appropriate logging and error handling.
6. Avoid hardcoded credentials or secrets.
7. Follow Unity Catalog naming and access conventions.
8. Avoid destructive operations by default.
9. Use DataFrame APIs and Spark SQL appropriately.
10. Make notebook cells executable in dependency order.
11. Avoid unnecessary third-party dependencies.
12. Make source and target configurations easy to update.

## Phase 5: Validate the Generated Notebook

After generating the notebook:

1. Verify that the file is valid .ipynb JSON.
2. Verify that the notebook contains properly structured Markdown and code cells.
3. Check the generated Python for syntax errors.
4. Review imports, variable references, and transformation dependencies.
5. Check that referenced source tables and columns exist in the available definitions.
6. Verify that no unsupported assumptions were introduced.
7. Identify any logic that requires additional information.
8. Do not claim runtime validation unless the notebook has actually been executed successfully against Databricks.
9. Do not attempt to write to production Unity Catalog tables during development.
10. Preserve all original Power BI project files.

## Final Deliverables

Update the existing file:

`powerbitodatabricks.ipynb`

Also provide a concise migration summary containing:

1. Power BI source tables identified.
2. Power Query transformations converted.
3. DAX calculations converted or deferred.
4. Databricks source tables required.
5. Unity Catalog output tables planned.
6. Unresolved source mappings or dependencies.
7. Logic that could not be migrated automatically.
8. Steps required to execute the notebook in Databricks.
9. Validation steps required to confirm parity with Power BI.

## Critical Instructions

- Inspect the actual Power BI project files before generating code.
- Do not generate generic sample transformations unrelated to my project.
- Do not fabricate business logic, source data, or schemas.
- Preserve the original data transformation behavior as accurately as possible.
- If information is missing, implement independent portions and document the blocked portions clearly.
- Do not modify or delete the original Power BI project.
- Do not execute destructive operations.
- Do not push code to GitHub automatically.
- Focus on delivering a valid, production-oriented Databricks notebook that can be reviewed, configured, tested, and deployed.

Begin by inspecting the current VS Code workspace, then implement the notebook.
