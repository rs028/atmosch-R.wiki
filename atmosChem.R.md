    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350))

Example: calculate air density for a range of temperatures and pressures

    out1 <- fAirND(data.df$Temp, data.df$Press)

Example: calculate air density for a range of temperatures at standard pressure

    out2 <- fAirND(data.df$Temp, 101325)
