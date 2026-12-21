CLAIMS INSIGHTS AD HOC - TECHNICAL CONTEXT
(Plain-text version of the technical documentation, last updated 2026-12-16, plus updates through 2026-12-21)

==================================================
1. OVERVIEW AND ARCHITECTURE
==================================================
Claims Insights Ad Hoc is a Power BI report that rebuilds the ROCK dashboard on the claims presentation layer. Users pick their own columns, metrics and filters. For in-scope source systems, its claim and feature counts match ROCK.

Why a rebuild: ROCK runs on one wide table (Rock, built from rock_staging) that gathers raw data from every source system. Its amounts are pre-calculated columns in Databricks; the ROCK PBIP only imports them (only Row_Count and Claims Count are DAX measures). Claims Insights uses a star schema on the governed presentation layer instead. Each table loads separately and is joined by relationships in the model.

Data flow (medallion layers):
- Bronze (raw): edl_raw - owner EDL
- Silver (refined): claims refined ETL - owner Claims ETL team
- Gold (presentation): sttst6_edl.shadow_edw_dbo (TST6) - owner Claims ETL team
- Semantic model and report: Power BI, Import mode - owner Claims Insights team

How data is loaded:
- Every table loads through Value.NativeQuery against the Databricks SQL warehouse, in Import mode.
- Each query is one read-only SELECT. Filters such as Current_Row_Indicator = 'Y', joins and derived flags run in Databricks, so only the needed rows reach Power BI.
- Target design: data logic in EDL views, not in Power BI. The data engineering team has been asked to build per-table views in the presentation layer; Power BI will then import the views. Column list pending the mapping document.
- Claim dimensions hold all claims (about 2.25M-2.29M folders, about 2.46M features). Fact history currently starts at accounting period 202001.

==================================================
2. DATA MODEL AND QUERIES
==================================================
One row per claim feature (dim_claim_feature_base) is at the centre. Claim, examiner, policy, calendar and lookup tables filter it through single-direction relationships.

TABLES (source = sttst6_edl.shadow_edw_dbo unless noted)
- dim_claim_feature_base: dim_claim_feature_base + feature and folder status history. One row per feature. Current rows only, deduplicated by Claim_Feature_Claim_Id (QUALIFY ROW_NUMBER over lower(id) ORDER BY Valid_From_Date DESC). Adds Void_Flag (Y when the claim or the feature is void).
- dim_claim_folder_base: dim_claim_folder_base + dim_claim_folder_primary_examiner_history + folder status history. One row per claim folder. Current rows only, deduplicated by Claim_Folder_Id. Adds Primary_Claim_Examiner_Id (current primary examiner) and Claim_Status.
- dim_claim_examiner: dim_claim_examiner_sd (sensitive table, access approved). One row per examiner (about 1,484). Current rows only. Blank names fall back to the examiner code. CE_Person_Code = trimmed code, used for the hierarchy join.
- hierarchy_pivot: sandbox_rock_prod.rock.hierarchy_pivot (ROCK). One row per employee per manager level. Multi-level Workday manager hierarchy, limited to current examiners.
- dim_commercial_agreement_base: one row per policy version. Current policies linked to a current claim folder. Policy dates, number, producer.
- dim_coverage_component_base: one row per coverage component. Components linked to a current feature.
- fact_claim_feature_payment_log, fact_claim_feature_reserve_log: one row per transaction. Accounting periods from 202001 onward.
- dim_accounting_period: one row per month (200001 to 202612). Accounting_Period_Id in yyyymm, plus Q1-Q4 Quarter column.
- Void Option: entered table, 2 rows (No -> N, Yes -> Y). Feeds the "Include Void Claims?" slicer.
- Lookups: dim_claim_type, dim_claim_cause_of_loss, dim_claim_exposure_type, dim_external_source, dim_internal_legal_entity, dim_legacy_producer, dim_underwriter. One row per code. Descriptions for claim and policy filters.

KEY RELATIONSHIPS
- dim_claim_folder_base[Claim_Folder_Id] -> dim_claim_feature_base[Claim_Folder_Claim_Id]: one to many, folder filters feature.
- dim_claim_examiner[Claim_Examiner_Id] -> dim_claim_folder_base[Primary_Claim_Examiner_Id]: one to many, examiner filters folder.
- hierarchy_pivot[Emplid] -> dim_claim_examiner[CE_Person_Code]: many to many, hierarchy filters examiner.
- Void Option[Void_Flag] -> dim_claim_feature_base[Void_Flag]: one to many.
- Coverage component, exposure type, external source -> dim_claim_feature_base: lookups filter feature (single direction).
- Claim type, cause of loss, commercial agreement -> dim_claim_folder_base: lookups filter folder.
- dim_claim_feature_base, dim_accounting_period, dim_internal_legal_entity -> payment and reserve fact tables: one to many.
- Only the Ad Hoc field picker relationship is bidirectional. dim_underwriter has no relationship (out of scope).
- Extra source-code columns on other tables (e.g. dim_coverage_component_base.External_Source_Code_Id) are intentionally NOT related, to avoid ambiguous paths. Reference tables such as dim_product use source code "16REF" (reference data), not a claims source.

MEASURES (Metrics table)
- Feature Count (No. of Rows) = COUNTROWS ( dim_claim_feature_base ). ROCK: Row_Count = COUNTROWS('Rock').
- Claim Count (No. of Claims) = DISTINCTCOUNT ( dim_claim_feature_base[Claim_Folder_Claim_Id] ). ROCK: Claims Count = DISTINCTCOUNT('Rock'[Claim_Number]).
- Case Loss Reserve (To-Date) = sum of Case_Loss_Reserve_Amount for all periods up to the selected one. ROCK: Loss_Reserves.
- Case ALAE Reserve (To-Date) = General + Supervisory ALAE reserve, up to selected period. ROCK: Expense_Reserves (+ Supervisory_Expense_Reserve).
- Open Reserve = Case Loss Reserve + Case ALAE Reserve (To-Date). ROCK: Loss_Reserves + Expense_Reserves.
- Paid To-Date = Loss + General + Supervisory ALAE paid, up to selected period. ROCK: Loss_Paid + Expense_Paid.
- Gross Incurred (To-Date) = Open Reserve + Paid To-Date (in progress). ROCK: Total_Incurred.
Notes:
- Counts come from a dimension, so Accounting Year/Quarter/Month slicers change amounts but not counts (same as ROCK). Splitting counts by accounting year repeats the same total on every row.
- ROCK counts distinct claim numbers; this model counts distinct claim IDs, so a claim number shared by two source systems counts twice here.
- Currency format: $#,##0.00;-$#,##0.00;$0.00

REPORT
- Ad Hoc field picker = field parameter table "Ad Hoc Fields" (columns: label, NAMEOF(field), order, group, group order). Groups: Calendar (0), Claim Fields (1), Policy Fields (2), Metrics (3). Claim Number = order 0 and Claim Feature Key = order 1 so they are always the first two columns (product owner request).
- Selected Filters measure: shows a summary of every active slicer; void shows "Void Claims Only" only when Yes.
- Slicer panels (vertical): Claim Filters, HR Hierarchy Filters (Manager Name, Claim Examiner Name, CE Person Code, Producer Name), Policy Filters (Coverage Description).
- "Clear all slicers" button runs the "Default State" bookmark (Data on, Display off, current page): Claim Number + Claim Feature Key selected, Void = No, all else cleared.
- Slicers use a visual-level filter Feature Count > 0 so they list only values that still have data (not for accounting period slicers, Legal Entity, Void, or the field picker).

==================================================
3. BUSINESS RULES
==================================================
Claims vs features:
- A claim (folder) can have several features. ROCK shows one row per feature, so "No. of Rows" counts features and "No. of Claims" counts distinct claims.
- Accounting Year/Quarter/Month come from the transaction facts, so they filter amounts only. ROCK has no accounting period; its amounts are the position as of its last refresh.

Void claims ("Include Void Claims?"):
- Rule: a feature is void when its claim status or its feature status is Void (substatus code V), current rows only.
- Slicer: No (default) shows only non-void rows. Yes shows ONLY void rows (same as ROCK). ICON has no voids, so it drops out of the Source System list when Yes is selected.
- Source: dim_claim_feature_status_history with dim_claim_feature_substatus, and dim_claim_folder_status_history with dim_claim_folder_substatus. Combined flag calculated in the dim_claim_feature_base SQL as Void_Flag.

HR hierarchy (Manager, Claim Examiner, CE Person Code):
- A claim is linked to its current primary examiner (dim_claim_folder_primary_examiner_history, current row).
- The examiner's code (CE_Person_Code) matches the Workday Emplid in ROCK's hierarchy_pivot (emplid had trailing spaces; trimmed).
- The hierarchy is multi-level: selecting a manager returns everyone under them at any level.
- Examiner Supervisor field = direct supervisor from dim_claim_examiner_sd.
- Examiners keyed by legacy codes (e.g. PEW...) don't match a Workday Emplid, so they don't appear under a manager.

Financial measures (confirmed against ROCK table on ICON and PRIMIS claims):
- Total (Gross) Incurred = Loss Paid + Expense Paid + Loss Reserves + Expense Reserves.
- Net Total Incurred = Total Incurred - Open Recovery Reserve.
To-date logic:
- Sum all transactions up to the selected period: FILTER ( ALL ( dim_accounting_period ), Accounting_Period_Id <= MAX ( Accounting_Period_Id ) ).
- Keep only non-recovery rows: Claim_Recovery_Type_Id = "-1" (being added).
- Expense (ALAE) includes General and Supervisory amounts.
- Fact history starts at 202001, so to-date figures for older claims are incomplete until full history is loaded.

Policy data:
- Policies exist only for ERMS, Primis, ICON and Paragon. ISIS, PZAZ and Maverick have no policy (policy fields blank).
- Claims join to policy as a left join, so claims without a policy still count.

Date sources:
- Claim Folder Open/Closed/Reopened: dim_claim_folder_base
- Claim Feature Open/Reopened: dim_claim_feature_base
- Policy Effective/Expiration: dim_commercial_agreement_base
- Accounting Year/Quarter/Month: dim_accounting_period (through the facts)

==================================================
4. VALIDATION AND KNOWN GAPS
==================================================
For in-scope source systems, counts match ROCK. Differences trace to excluded/out-of-scope sources or a small status-data difference.

Test results (Include Void = No, no date filters) - ROCK claims/rows vs Claims Insights claims/rows:
- T1 Source = ICON: 519,644 / 571,035 vs 519,644 / 571,035 - exact match.
- T2 Source = PRIMIS: 322,736 / 356,538 vs 322,891 / 356,696 - +158 rows, status-data difference.
- H1 Manager A (mid-level): 10,477 / 10,582 vs 10,213 / 10,229 - pass; gap = Paragon + Smartsheet rows.
- H2 top-level executive, Source = ICON: match.
- H3 Manager B: 640 / 648 vs 612 / 621 - pass; gap = Paragon/Smartsheet.
- H4 Manager C: 3,841 / 3,845 vs 3,826 / 3,829 - pass; gap = 16 Paragon rows.
- H5 manager on ICON: 4,629 / 6,113 both - exact, all 7 examiners match.
- E1 single examiner: 3,826 / 3,829 both - exact.
- H9 Producer on PRIMIS: 26 / 26 both - exact, every examiner matches. On ICON, ROCK's producer is ~90% null while Claims Insights fills it from the policy (definition difference).
ROCK producer fill rate by source: PRIMIS 100%, ClaimCenter 97%, Paragon RV 48%, ERMS 34%, ICON 10%, others 0%.

PRIMIS gap: 158 features ROCK treats as void (raw status = Void) while presentation's current substatus is O, C or RC. Model logic matches; status data differs.

Source system comparison (feature rows, ROCK vs sttst6):
- ICON 571,035 vs 571,035 - exact
- PRIMIS 367,669 vs 367,669 - exact
- PROFIT 227,476 vs 227,476 - defunct, not used for validation
- Maverick 279,460 vs 279,385 - within 75
- ISIS 96,750 vs 96,749 - within 1
- PZAZ 4,480 vs 4,463 - within 17
- ClaimCenter (Guidewire) 120,566 vs 93,239 - out of scope; 335 features have no current row
- Paragon RV, Paragon Property, AS400 (codes 10, 09, 11) 532,148 vs 395,386 - excluded by design; loaded by MPL data mart
- ERMS 389,178 vs 145,851 current rows (271,455 all rows incl. history) - open question
- CCON 328,497 - not loaded
- Smartsheet ~3,500 - not loaded

Phase 1 limits:
- dim_claim_folder_primary_examiner_history / secondary examiner history: not for legacy systems (USBDATA-3123).
- fact_claim_feature_payment_log / reserve_log: ClaimCenter only (USBDATA-3124) - amounts empty for legacy claims.
- Folder, feature, status tables, claimant: all systems.
- Litigation, insured payments: Primis and ICON only.

Other known gaps:
- Legal Entity: claim-level in ROCK; only on fact tables in presentation, so it filters amounts not counts, and selecting an entity with no fact rows returns nothing. Parked; slicer to be hidden until a claim-level legal entity exists.
- Underwriter: no relationship; out of scope.
- Examiner names: dim_claim_examiner_sd gives full legal names; ROCK shows Workday short names.
- Fact history starts at 202001.
- Manager Name slicer is slow (hierarchy_pivot size + many-to-many); planned fix: slim hierarchy bridge view + distinct manager list.
- Comparisons: compare full-population totals against sandbox_rock_prod.rock.rock; keep ROCK relative date slicers off.

Open questions:
- Will examiner histories and legacy payment/reserve facts be in the release we deploy against?
- Why do 158 PRIMIS features show Void in ROCK but O/C/RC in presentation?
- Should Claims Insights filter out the ~395K Paragon/AS400 rows in sttst6?
- Does ROCK roll Optimed Health, PRAM and Surety 007 into ERMS or CCON?
- Is a claim-level legal entity planned?
- Net Incurred: minus open recovery reserve (ROCK) or minus salvage received?
- Mapping from legacy examiner codes to Workday Emplids, and a preferred-name column?
- Where does ROCK take Producer from; should Claims Insights match ROCK or keep the policy producer?
- Does any date logic apply claims-made (reported date) vs occurrence (loss date)?

Next steps: data engineering builds per-table views (current rows, dedupe, void flag, hierarchy bridge built in); joint metrics review with the product owner from early January; then set a UAT date.
