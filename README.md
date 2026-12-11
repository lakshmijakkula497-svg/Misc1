VAR mgr =
    IF (
        ISFILTERED ( hierarchy_pivot[ManagerName] ),
        "Manager: " & SELECTEDVALUE ( hierarchy_pivot[ManagerName], "Multiple" )
    )
