Example: convert relative humidity data

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          RH=c(45,65,65,75,75))

    df1 <- fHumid(data.df$RH, "RH", "AH", data.df$Temp)
    df2 <- fHumid(data.df$RH, "RH", "PPM", data.df$Temp, data.df$Press)

Example: 

  dts <- c("01-01-15 12:00","01-02-15 12:00","01-03-15 12:00",
           "01-04-15 12:00","01-05-15 12:00","01-06-15 12:00",
           "01-07-15 12:00","01-08-15 12:00","01-09-15 12:00",
           "01-10-15 12:00","01-11-15 12:00","01-12-15 12:00")
  dt <- fChronStr(dts, "d-m-y h:m")


declination
  ## - summer solstice = +0.41 rad
  ## - winter solstice = -0.41 rad
  ## - spring and autumn equinoxes = 0 rad