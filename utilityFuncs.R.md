**fListWS()** and **fCLearWS()**

Example: list objects (variables/functions) and clear workspace.

Note that the naming convention for `atmosch-R` is: lowercase _f_ followed by a capital letter (functions) and lowercase _f_ followed by a dot (variables). Therefore any variable or functions with similar name may be listed as part of `atmosch-R`.

    fListWS()            # list all objects, except atmosch-R
    fListWS("atmosch")   # list only atmosch-R objects
    fCLearWS()           # delete all objects, except atmosch-R

**fVarName()**

Example: return the name of a variable in a data.frame.

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350))

    fVarName(data.df$Temp)
    fVarName(data.df["Temp"])
    fVarName(data.df[1])
    fVarName(data.df[,1])      # NOTE: currently does not work, see issue #1

**fChronStr()** and **fFindIdx()**

Example: convert time to [chron](https://cran.r-project.org/web/packages/chron/index.html) format and find the point in a timeseries immediately before a given date/time.

    data.df  <- data.frame(Time=c("02.06.15 10:05:00","02.06.15 10:05:30","02.06.15 10:06:00",
                                  "02.06.15 10:06:30","02.06.15 10:07:00","02.06.15 10:07:30",
                                  "02.06.15 10:08:00","02.06.15 10:08:30","02.06.15 10:09:00"),
                           CONC1=c(1,2,3,4,5,6,7,8,9))

    data.df$Datetime <- fChronStr(data.df$Time, "d.m.y h:m:s")

    a1 <- fFindIdx(data.df$Datetime, "LE", chron("06/02/15", "10:07:15", format=c("m/d/y","h:m:s")))
