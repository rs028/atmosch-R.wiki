    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350))

Example: convert temperature to K and pressure to mbar

    out1 <- fConvTemp(data.df$Temp, "K", "C")
    out2 <- fConvPress(data.df$Press, "Pa", "mbar")
