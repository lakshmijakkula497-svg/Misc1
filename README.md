I'm rebuilding filters from the ROCK claims dashboard in my own Power BI model, and I need to trace each ROCK column back to its source in edl.edw_dbo. Please only read data and metadata; don't create or change anything.

CONTEXT
- ROCK reads one flat table: sandbox_rock_prod.rock.rock (one row per claim feature, key = Claim_Feature_Key). It is built upstream from edl.edw_dbo tables.
- My model uses these edl.edw_dbo tables: dim_claim_folder_base, dim_claim_feature_base, dim_commercial_agreement_base, fact_claim_feature_payment_log, fact_claim_feature_reserve_log, dim_date.
- Existing relationships: dim_claim_folder_base -> dim_claim_feature_base (Claim_Folder_Id / Claim_Folder_Claim_Id), dim_claim_feature_base -> both fact tables (Claim_Feature_Claim_Id).
- I use the "base" tables (current rows) rather than the _sd / _hist history tables, where possible.

PART 1 - For EACH Rock column below, tell me:
1. Source table in edl.edw_dbo
2. Source column
3. Lookup table needed, if the source holds an Id/code rather than the readable value
4. Join path from that table to dim_claim_folder_base or dim_claim_feature_base (list every table and key in the chain)
5. Grain (claim folder, claim feature, policy, coverage, examiner...)
6. Any transformation applied in the Rock build (CASE logic, renames, concatenation, filters like current row)
7. Confidence (confirmed / likely / guess)

Columns I can't find yet:
Claim_Folder_Open_Date, Claim_Folder_Closed_Date, Accident_Date, Claim_Accident_State, Claim_Status, Claim_Folder_Calculated_Status, Claim_Examiner_Department, Claim_Examiner_Is_Active, Master_Companion_Flag, Conformed_Cat_Event_Name, Loss_Type, Loss_Description, PrimaryContributingFactor, SecondaryContributingFactor, Litigation_Start_Date

Columns with a likely match - please confirm or correct:
- Claim_Number -> dim_claim_folder_base.Claim_Folder_Number_Text?
- Source_System -> dim_external_source?
- Exposure_Code -> lookup on dim_claim_feature_base.Claim_Exposure_Type_Id? (Rock also has Derived_Exposure_Code and Exposure_Type - how do they differ?)
- Coverage_Code -> dim_coverage_component_base.Legacy_Coverage_Code or dim_coverage_markel_subdivision.Coverage_Code?
- Coverage_Description_Text -> dim_coverage_component_base.Legacy_Coverage_Description_Text?
- Risk_State -> dim_commercial_agreement_base.Predominant_Legacy_Risk_State_Code or dim_lob_ins_obj_component_base.Legacy_Financial_Risk_State_Code?
- Legacy_Class_Code / Legacy_Class_Description -> dim_coverage_component_base or dim_commercial_agreement_base?

Columns I believe are confirmed - just give me the join path:
- Claim_Type -> dim_claim_type.Claim_Type_Name via dim_claim_folder_base.Claim_Type_Id
- Claim_Feature_Status -> dim_claim_feature_status.Claim_Feature_Status_Name (which column on dim_claim_feature_base joins to it?)
- Legal_Entity -> dim_internal_legal_entity.Internal_Legal_Entity_Name via Internal_Legal_Entity_Id
- Cause_Of_Loss_Description -> dim_claim_cause_of_loss.Claim_Cause_Of_Loss_Description_Text via dim_claim_folder_base.Claim_Cause_Of_Loss_Id
- Product_Line1_Name / Product_Line2_Name -> dim_product_line (which Id joins it to a claim feature?)

PART 2 - Business logic questions:
1. How is Claim_Folder_Calculated_Status derived (which tables, and what are the OPEN / RE-OPENED / CLOSED rules)?
2. What defines a "void" claim? (The ROCK dashboard has an "Include Void Claims?" filter that defaults to No.)
3. How are Total_Incurred, Net_Total_Incurred and Source_TotalIncurred calculated, and from which fact tables? Which one is "Gross Total Incurred"?
4. Where does the "Division View" mapping (Product Line 1/2 -> Division and Product Vertical) come from? Is there a table in Databricks for it?
5. If you can see how sandbox_rock_prod.rock.rock is built (notebook, job or view SQL), please share that SQL or its location.

OUTPUT FORMAT
- Part 1 as one table with these columns: Rock Column | Source Table | Source Column | Lookup Table | Join Path | Grain | Transformation | Confidence
- Part 2 as numbered answers
- Then one example read-only SELECT that joins dim_claim_feature_base to the source tables for 5 sample claims, returning Claim_Number plus all the columns above, so I can compare the values with ROCK.
