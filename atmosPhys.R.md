Input data:

    data.df <- data.frame(GMT = c(chron("03/15/10","22:00:00"),
                                  chron("03/16/10","08:00:00"),
                                  chron("03/16/10","15:00:00")),
                          Lat = c(45.3, 45.9, 46.5),
                          Long = c(-15.2, -15.4, -15.6))

**fSolar()**

Calculate the angles (in radians) between Sun and Earth at given location and time.

    df1 <- fSolar(data.df$Lat, data.df$Long, data.df$GMT)
    df2 <- fSolar(45.9, -15.4, data.df$GMT)
    df3 <- fSolar(45.9, -15.4, chron("03/16/10","08:00:00"))

The sun declination is the angle between the Sun and Earth's equatorial plane. In the northern hemisphere it is +0.41 rad at the summer solstice, -0.41 rad at winter solstice, 0 rad at the spring and autumn equinoxes.

By convention, latitude North is positive and latitude South is negative, longitude East is positive and longitude West is negative. 

*N.B.*: leap years are not implemented, see issue [#7](/rs028/atmosch-R/issues/7).
