EVALUATE
VAR t =
    SUMMARIZECOLUMNS(
        'Rock'[Claim_Number],
        'Rock'[Source_System],
        'Rock'[Risk_State],
        "Total Incurred", SUM( 'Rock'[Total_Incurred] )
    )
VAR f =
    FILTER(
        t,
        NOT ISBLANK( 'Rock'[Risk_State] )
            && 'Rock'[Source_System] <> "ERMS"
            && [Total Incurred] > 1000
    )
RETURN
    SAMPLE( 12, f, [Total Incurred], ASC )
