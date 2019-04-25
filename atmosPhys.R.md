**fSolar()**

Example: calculate the angles (in radians) between Sun and Earth at 45N, 15W between March and November 2010 (hourly).

    chron.df <- seq(chron("03/15/10","00:00:00"), chron("10/15/10","00:00:00"), 60/1440)

    df1 <- fSolar(45, -15, chron.df)

The sun declination is the angle between the Sun and Earth's equatorial plane. In the northern hemisphere it is +0.41 rad at the summer solstice, -0.41 rad at winter solstice, 0 rad at the spring and autumn equinoxes.

By convention, latitude North is positive and latitude South is negative, longitude East is positive and longitude West is negative.

NB: see issue [#7](https://github.com/rs028/atmosch-R/issues/7).