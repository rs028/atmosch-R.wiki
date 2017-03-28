Example: convert relative humidity data.

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          RH=c(45,65,65,75,75))

    df1 <- fHumid(data.df$RH, "RH", "AH", data.df$Temp)
    df2 <- fHumid(data.df$RH, "RH", "PPM", data.df$Temp, data.df$Press)

Example: calculate the angles (in radians) between Sun and Earth at 45N, 15W on the first of each month at midday.

By convention latitude North is positive and latitude South is negative, longitude East is positive and longitude West is negative.

    dt.str <- c("01-01-15 12:00","01-02-15 12:00","01-03-15 12:00",
                "01-04-15 12:00","01-05-15 12:00","01-06-15 12:00",
                "01-07-15 12:00","01-08-15 12:00","01-09-15 12:00",
                "01-10-15 12:00","01-11-15 12:00","01-12-15 12:00")

    dt.chr <- fChronStr(dt.str, "d-m-y h:m")
    df1 <- fSolar(45, -15, dt.chr)

The sun declination is angle between the Sun and Earth's equatorial plane. In the northern hemisphere it is +0.41 rad at the summer solstice, -0.41 rad at winter solstice, 0 rad at the spring and autumn equinoxes.