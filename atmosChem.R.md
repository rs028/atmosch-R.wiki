**fAirND()**

Example: calculate air number density (in molecule cm-3).

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350))

    df1 <- fAirND(data.df$Temp, data.df$Press)
    df2 <- fAirND(data.df$Temp, 101325)
    df3 <- fAirND(290, 101350)

**fFractO1D()**

Example: calculate fraction of O1D reacting with water to form OH radicals.

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          H2O=c(8.5e+16,1.2e+17,2.4e+17,3.6e+17,4.8e+17))

    df1 <- fFractO1D(data.df$H2O, data.df$Temp, data.df$Press)
    df2 <- fFractO1D(data.df$H2O, 280, 101325)
    df3 <- fFractO1D(8.5e+16, 275, 101300)
