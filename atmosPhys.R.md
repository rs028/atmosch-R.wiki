    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          RH=c(45,65,65,75,75))

Example:

    out1 <- fHumid(data.df$RH, "RH", "PPM", data.df$Temp)
    > out1
    3113.438  4503.420  6404.844 14410.086 14410.086

Example:

    out2 <- fHumid(data.df$RH, "RH", "PPM", data.df$Temp, data.df$Press)
    > out2
    3114.209  4503.420  6404.844 14406.480 14406.480