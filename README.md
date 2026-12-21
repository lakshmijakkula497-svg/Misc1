Context: ROCK is the existing Power BI report we're replacing (reference only). Claims Insights is the new report built on the Databricks presentation layer (sttst6_edl.shadow_edw_dbo).

Rules:

• Never modify anything in the ROCK folder; it's read-only reference.
• Only edit files in Claims Insights, and show me the diff before any change.
• Don't run commands against Databricks or anything outside these folders.
• Ignore .pbi/cache.abf files (data cache) and don't commit them to Git.

First task: read both projects and give me a summary: the tables, columns, measures, and relationships in each, and which ROCK export columns don't have an equivalent in Claims Insights yet.
