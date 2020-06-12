**fAtchemOut()**

    xx1 <- list("speciesConcentrations.output", "environmentVariables.output")
    df1 <- fAtchemOut("../test_files/", xx1, "01-07-15 00:00:00")

**fAtchemRates()**

    df1 <- fAtchemRates("../test_files/", "productionRates.output", "OH", "01-07-15 00:00:00")
    df2 <- df1[[1]]   ## list of reactions
    df3 <- df1[[2]]   ## reaction rates
