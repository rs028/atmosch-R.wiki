Example: convert temperature and pressure data

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350))

    df1 <- fConvTemp(data.df$Temp, "K", "C")
    df2 <- fConvPress(data.df$Press, "Pa", "mbar")
