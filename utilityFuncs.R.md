Example: 

    fVarName(var.dat)

Example: convert time to [chron](https://cran.r-project.org/web/packages/chron/index.html) format and find the point in a timeseries immediately before a given date/time.

    data.df  <- data.frame(Time=c("02.06.15 10:05:00","02.06.15 10:05:30","02.06.15 10:06:00",
                                  "02.06.15 10:06:30","02.06.15 10:07:00","02.06.15 10:07:30",
                                  "02.06.15 10:08:00","02.06.15 10:08:30","02.06.15 10:09:00"),
                           CONC1=c(1,2,3,4,5,6,7,8,9))

    data.df$Datetime <- fChronStr(data.df$Time, "d.m.y h:m:s")

    a1 <- fFindIdx(data.df$Datetime, "LE", chron("06/02/15", "10:07:15", format=c("m/d/y","h:m:s")))