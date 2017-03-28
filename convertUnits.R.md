Example: convert temperature and pressure data.

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350))

    df1 <- fConvTemp(data.df$Temp, "K", "C")
    df2 <- fConvPress(data.df$Press, "Pa", "mbar")

Example:  convert concentrations from ppb to molecule cm-3.

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          CONC1=c(1,2,2,3,3),
                          CONC2=c(1,1,2,2,3))

    df1 <- fConcGas(data.df[,3:4], "ppb", "ND", data.df$Temp, data.df$Press)
    df2 <- fConcGas(data.df[,3:4], "ppb", "ND", 290, 101350)

Example: convert concentrations from mole m-3 to microgram m-3.

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          CONC1=c(1e-8,2e-8,2e-8,3e-8,3e-8),
                          CONC2=c(1e-8,1e-8,2e-8,2e-8,3e-8),
                          CONC3=c(1e-7,1e-7,2e-7,2e-7,3e-7))
    mass.df <- c(18,23,46)

    df1 <- fConcGas(data.df[,3:5], "MD", "UG", data.df$Temp, data.df$Press, mass.df)
    df2 <- fConcGas(data.df[,3:5], "MD", "UG", data.df$Temp, 101325, 46)
