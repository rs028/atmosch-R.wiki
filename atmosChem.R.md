**fAirND()**

Example: calculate the air number density (in molecule cm-3).

    data.df <- data.frame(Temp = c(298,300,302),
                          Press = c(101300,101400,101500))

    df1 <- fAirND(data.df$Temp, data.df$Press)
    df2 <- fAirND(data.df$Temp, 101400)
    df3 <- fAirND(300, 101400)

**fFractO1D()**

Example: calculate the fraction of O1D reacting with water to form OH radicals.

    data.df <- data.frame(Temp = c(298,300,302),
                          Press = c(101300,101400,101500),
                          H2O = c(1e19,2e19,3e19))

    df1 <- fFractO1D(data.df$H2O, data.df$Temp, data.df$Press)
    df2 <- fFractO1D(data.df$H2O, 300, 101400)
    df3 <- fFractO1D(2e19, 300, 101400)
