**fConvTemp()**, **fConvPress()**

Example: convert temperatures and pressures.

    data.df <- data.frame(Temp = c(298,300,302),
                          Press = c(101300,101400,101500))

    df1 <- fConvTemp(data.df$Temp, "K", "C")
    df2 <- fConvTemp(300, "K", "C")

    df3 <- fConvPress(data.df$Press, "Pa", "mbar")
    df4 <- fConvPress(101400, "Pa", "mbar")

**fConvAngle()**, **fConvTime()**

Example: convert angles and times.

    df1 <- fConvAngle(33, "deg", "rad")
    df2 <- fConvTime(c(4,5,6), "day", "min")

**fConvSI**

Example: convert multiples and fractions.

    df1 <- fConvSI(1.2e-4, "K", "c")     # convert Kilo(grams/meters/etc...) to centi(grams/meters/etc...)
    df2 <- fConvSI(1.2e+2, "-", "u")     # convert grams/meters/etc... to micro(grams/meters/etc...)

***

**fConcGas()**

Example:  convert concentrations from ppb to molecule cm-3 and vice-versa.

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          CONC1=c(1,2,2,3,3),
                          CONC2=c(1,1,2,2,3))

    df1 <- fConcGas(data.df[c("CONC1","CONC2")], "ppb", "ND", data.df["Temp"], data.df["Press"])
    df2 <- fConcGas(2.2e12, "ppb", "ND", 290, 101350)

**fConcGas()** and **fConcAq()**

Example: convert concentrations from mole m-3 to microgram m-3 in gas-phase and in aqueous-phase.

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          CONC1=c(1e-8,2e-8,2e-8,3e-8,3e-8),
                          CONC2=c(1e-8,1e-8,2e-8,2e-8,3e-8),
                          CONC3=c(1e-7,1e-7,2e-7,2e-7,3e-7))
    mass.df <- c(18,23,46)

    df1 <- fConcGas(data.df[,3:5], "MD", "UG", data.df$Temp, data.df$Press, mass.df)
    df2 <- fConcAq(data.df[,3:5], "MD", "UG", mass.df)

**fHumid()**

Example: convert relative humidity data.

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          RH=c(45,65,65,75,75))

    df1 <- fHumid(data.df$RH, "RH", "AH", data.df$Temp)
    df2 <- fHumid(data.df$RH, "RH", "PPM", data.df$Temp, data.df$Press)
