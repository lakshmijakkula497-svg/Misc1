I'll run an information_schema query and save the results as columns.csv in the project folder. Use that as the verified column list.

2 of 6: Feature Count (your earlier answer was pasted into the wrong box)

Intentional. dim_claim_feature_base is deduplicated to one row per Claim_Feature_Claim_Id, so COUNTROWS = distinct feature count. Validated: ICON 571,035 in both. Whether Claim_Feature_Key is unique in ROCK isn't verified yet; I'll run a COUNT(*) vs COUNT(DISTINCT) check myself.

3 of 6: Delta vs snapshot. This is an important question, and we haven't verified it.

Not verified. We assumed each reserve-log row is a change (delta), since it's a transaction log and the inception-to-date approach sums all periods up to the selected one. Please write me a read-only check: for a few ClaimCenter features, list the reserve-log rows by period, so I can see whether amounts look like changes or running balances. Don't change the measures until confirmed.

4 of 6: Recovery type

Not confirmed. Another team's working DAX uses = "-1" (string), so it's probably a string. Check the data type in the TMDL. SUBRO / CLAIMCOST / EXPENSE_MKL are probably values of a different column, not Claim_Recovery_Type_Id. List the payment-log columns that could contain them.

5 of 6: HR slicers / Legal Entity

Yes, switch the HR slicers to Feature Count > 0 for consistency (COUNTROWS is also cheaper than DISTINCTCOUNT). Legal Entity: remove its filter and hide the slicer while it's parked.

6 of 6: Cleanup

Leave them for now. List them separately as cleanup candidates, but don't include removals in the proposal. A teammate also works on this report, and I need to confirm with them first.
