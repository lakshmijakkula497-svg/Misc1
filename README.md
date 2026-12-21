Yes, they're intentionally the same. Both mean one row per claim feature. Our dim_claim_feature_base is deduplicated to one row per Claim_Feature_Claim_Id (QUALIFY ROW_NUMBER), so COUNTROWS equals a distinct count of features. Validated: ICON shows 571,035 in both ROCK and Claims Insights.

I believe Claim_Feature_Key is unique per row in ROCK, but I haven't verified it. Give me a read-only SQL query against sandbox_rock_prod.rock.rock that compares COUNT(*) with COUNT(DISTINCT Claim_Feature_Key), overall and by Source_System, and I'll run it myself.
