**fHumid()**

Example: convert relative humidity data.

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          RH=c(45,65,65,75,75))

    df1 <- fHumid(data.df$RH, "RH", "AH", data.df$Temp)
    df2 <- fHumid(data.df$RH, "RH", "PPM", data.df$Temp, data.df$Press)

***

**fSolar()**

Example: calculate the angles (in radians) between Sun and Earth at 45N, 15W between March and November 2010 (hourly).

    dt.chr <- seq(chron("03/15/10","00:00:00"), chron("10/15/10","00:00:00"), 60/1440)
    df1 <- fSolar(45, -15, dt.chr)

The sun declination is the angle between the Sun and Earth's equatorial plane. In the northern hemisphere it is +0.41 rad at the summer solstice, -0.41 rad at winter solstice, 0 rad at the spring and autumn equinoxes.

**N.B.**: by convention, latitude North is positive and latitude South is negative, longitude East is positive and longitude West is negative.

***
