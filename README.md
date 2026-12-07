---------------------------------------------------------------------
1. fact_claim_feature_payment_log
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT CAST(Accounting_Period_Id AS INT) AS Accounting_Period_Id,
                Claim_Feature_Claim_Id, Internal_Legal_Entity_Id, Claim_Recovery_Type_Id,
                Loss_Paid_Amount, General_ALAE_Paid_Amount, Supervisory_ALAE_Paid_Amount
         FROM sttst6_edl.shadow_edw_dbo.fact_claim_feature_payment_log
         WHERE Accounting_Period_Id >= 202501",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
2. fact_claim_feature_reserve_log
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT CAST(Accounting_Period_Id AS INT) AS Accounting_Period_Id,
                Claim_Feature_Claim_Id, Internal_Legal_Entity_Id, Claim_Recovery_Type_Id,
                Case_Loss_Reserve_Amount, Case_General_ALAE_Reserve_Amount, Case_Supervisory_ALAE_Reserve_Amount
         FROM sttst6_edl.shadow_edw_dbo.fact_claim_feature_reserve_log
         WHERE Accounting_Period_Id >= 202501",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
3. dim_accounting_period   (includes the Quarter column; sort-by settings are kept)
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT CAST(Accounting_Period_Id AS INT) AS Accounting_Period_Id,
                Accounting_Period_Name, Accounting_Period_Year_Number,
                Accounting_Period_Quarter_Number, Accounting_Period_Quarter_Name,
                Accounting_Period_Month_Number, Accounting_Period_Month_Code, Accounting_Period_Month_Name,
                Accounting_Period_Quarter_End_Indicator,
                concat('Q', Accounting_Period_Quarter_Number) AS Quarter
         FROM sttst6_edl.shadow_edw_dbo.dim_accounting_period
         WHERE Accounting_Period_Id BETWEEN 200001 AND CAST(date_format(current_date(), 'yyyyMM') AS INT)",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
4. dim_claim_feature_base
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT Claim_Feature_Claim_Id, Claim_Folder_Claim_Id, Claim_Exposure_Type_Id,
                COVC_Agreement_Version_Id, External_Source_Code_Id
         FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_base
         WHERE Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
5. dim_claim_folder_base   (examiner link built in - no merge/helper table needed)
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT fo.Claim_Folder_Id, fo.Claim_Folder_Number_Text, fo.Date_Of_Loss, fo.Reported_Date,
                fo.Loss_Location_Legacy_State_Code, fo.Claim_Folder_Description_Text,
                fo.Claim_Type_Id, fo.Claim_Cause_Of_Loss_Id, fo.CAC_Agreement_Version_Id,
                ex.Primary_Claim_Examiner_Id
         FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_base fo
         LEFT JOIN (
             SELECT Claim_Folder_Claim_Id, MAX(Primary_Claim_Examiner_Id) AS Primary_Claim_Examiner_Id
             FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_primary_examiner_history
             WHERE Current_Row_Indicator = 'Y' AND Effective_To_Date >= '9999-01-01'
             GROUP BY Claim_Folder_Claim_Id
         ) ex ON ex.Claim_Folder_Claim_Id = fo.Claim_Folder_Id
         WHERE fo.Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
6. dim_claim_type
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT Claim_Type_Id, Claim_Type_Name
         FROM sttst6_edl.shadow_edw_dbo.dim_claim_type
         WHERE Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
7. dim_external_source
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT External_Source_Code_Id, External_Source_Name
         FROM sttst6_edl.shadow_edw_dbo.dim_external_source
         WHERE Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
8. dim_claim_cause_of_loss
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT Claim_Cause_Of_Loss_Id, Claim_Cause_Of_Loss_Description_Text
         FROM sttst6_edl.shadow_edw_dbo.dim_claim_cause_of_loss
         WHERE Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
9. dim_claim_exposure_type
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT Claim_Exposure_Type_Id, Claim_Exposure_Type_Name
         FROM sttst6_edl.shadow_edw_dbo.dim_claim_exposure_type
         WHERE Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
10. dim_internal_legal_entity
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT Internal_Legal_Entity_Id, Internal_Legal_Entity_Name
         FROM sttst6_edl.shadow_edw_dbo.dim_internal_legal_entity
         WHERE Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
11. dim_commercial_agreement_base
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT CAC_Agreement_Version_Id, Policy_Number, Policy_Effective_Date, Policy_Expiration_Date,
                Underwriter_Id, Legacy_Producer_Id
         FROM sttst6_edl.shadow_edw_dbo.dim_commercial_agreement_base
         WHERE Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
12. dim_coverage_component_base
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT COVC_Agreement_Version_Id, Legacy_Coverage_Code, Legacy_Coverage_Description_Text
         FROM sttst6_edl.shadow_edw_dbo.dim_coverage_component_base
         WHERE Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
13. dim_claim_examiner   (HR filters: Claim Examiner, Manager, Department, CE Person Code)
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT Claim_Examiner_Id, Claim_Examiner_Name, Claim_Examiner_Code,
                Supervisor_Name, Claim_Handling_Location_Name
         FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
         WHERE Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
14. dim_underwriter   (UW filters: Underwriter, UW Supervisor, Underwriting Office)
    Supervisor_Name renamed to avoid clashing with the examiner's Supervisor_Name in slicers.
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT Underwriter_Id, Underwriter_Name,
                Supervisor_Name AS UW_Supervisor_Name, Underwriting_Office_Name
         FROM sttst6_edl.shadow_edw_dbo.dim_underwriter
         WHERE Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


---------------------------------------------------------------------
15. dim_legacy_producer   (Producer Name)
---------------------------------------------------------------------
let
    Source = DatabricksMultiCloud.Catalogs("adb-3012775336824955.15.azuredatabricks.net", "/sql/1.0/warehouses/f61df8bad2c195c6", [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null]),
    edl_Database = Source{[Name="sttst6_edl",Kind="Database"]}[Data],
    Result = Value.NativeQuery(edl_Database,
        "SELECT Legacy_Producer_Id, Producer_Name, Legacy_Producer_Name
         FROM sttst6_edl.shadow_edw_dbo.dim_legacy_producer
         WHERE Current_Row_Indicator = 'Y'",
        null, [EnableFolding=true])
in
    Result


=====================================================================
RELATIONSHIPS TO ADD FOR THE NEW TABLES (Model view)
=====================================================================
dim_claim_examiner[Claim_Examiner_Id]   1 -> * dim_claim_folder_base[Primary_Claim_Examiner_Id]
dim_underwriter[Underwriter_Id]         1 -> * dim_commercial_agreement_base[Underwriter_Id]
dim_legacy_producer[Legacy_Producer_Id] 1 -> * dim_commercial_agreement_base[Legacy_Producer_Id]
(single direction; existing relationships unchanged)
