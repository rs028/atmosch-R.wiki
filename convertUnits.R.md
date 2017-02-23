Example: convert temperature and pressure data

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350))

    df1 <- fConvTemp(data.df$Temp, "K", "C")
    df2 <- fConvPress(data.df$Press, "Pa", "mbar")

Example:  convert concentrations from ppb to molecule cm-3

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          PPB1=c(1,2,2,3,3),
                          PPB2=c(1,1,2,2,3))

    fConcGas(data.df[,3:4], "ppb", "ND", data.df$Temp, data.df$Press)

Example: convert concentrations from mole m-3 to microgram m-3

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          PPB1=c(1,2,2,3,3),
                          PPB2=c(1,1,2,2,3),
                          MM=c())

    fConcGas(data.df[,3:4], "MD", "UG", data.df$Temp, data.df$Press, data.df$MM)
