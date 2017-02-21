    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          RH=c(45,65,65,75,75))

Example: convert relative humidity to absolute humidity for a range of temperatures

    out1 <- fHumid(data.df$RH, "RH", "AH", data.df$Temp)

Example: convert relative humidity to parts-per-million for a range of temperatures and pressures

    out2 <- fHumid(data.df$RH, "RH", "PPM", data.df$Temp, data.df$Press)
