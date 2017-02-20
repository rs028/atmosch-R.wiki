Example:

    data.in <- data.frame(T=c(275,275,280,290,290),
                          P=c(101300,101325,101325,101350,101350))
    data.out <- fAirND(data.in$T, data.in$P)
