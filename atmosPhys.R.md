Example:

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          RH=c(45,65,65,75,75))

    out1 <- fHumid(data.df$RH, "RH", "PPM", data.df$Temp)
    out2 <- fHumid(data.df$RH, "RH", "PPM", data.df$Temp, data.df$Press)