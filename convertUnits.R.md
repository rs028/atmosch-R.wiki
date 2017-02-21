    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350))

Example:

    out1 <- fConvTemp(data.df$Temp, "K", "C")
    > out1
    1.85  1.85  6.85 16.85 16.85

Example:

    out2 <- fConvPress(data.df$Press, "Pa", "mbar")
    > out2
    1013.00 1013.25 1013.25 1013.50 1013.50
