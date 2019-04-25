**fListWS()** and **fCLearWS()**

Example: list objects (variables/functions) and clear workspace.

Note that the naming convention for `atmosch-R` is: lowercase _f_ followed by a capital letter (functions) and lowercase _f_ followed by a dot (variables). Therefore any variable or functions with similar name may be listed as part of `atmosch-R`.

    fListWS()            # list all objects, except atmosch-R objects
    fListWS("atmosch")   # list only atmosch-R objects
    fClearWS()           # delete all objects, except atmosch-R objects

**fMergeDF()**

Example: merge three sets of data using the time variable (in seconds).

    df1 <- data.frame(SEC=c(1,2,3,4,5,6), CONC=c(20,20,30,40,25,60))
    df2 <- data.frame(SEC=c(1,2,3,4,5,6), CONC=c(30,50,65,30,30,15))
    df3 <- data.frame(SEC=c(3,5,6), CONC=c(80,75,45))

    data.df <- fMergeDF(list(df1, df2, df3), "SEC", TRUE, list("_1","_2","_3"))

**fFindIdx()** and **fChronStr()**

Example: convert time to [chron](https://cran.r-project.org/web/packages/chron/index.html) format and find the point in a timeseries immediately before a given date/time (06/02/15 10:07:15).

    data.df  <- data.frame(Time=c("02.06.15 10:05:00","02.06.15 10:05:30","02.06.15 10:06:00",
                                  "02.06.15 10:06:30","02.06.15 10:07:00","02.06.15 10:07:30",
                                  "02.06.15 10:08:00","02.06.15 10:08:30","02.06.15 10:09:00"),
                           CONC1=c(1,2,3,4,5,6,7,8,9))

    data.df$Datetime <- fChronStr(data.df$Time, "d.m.y h:m:s")

    a1 <- fFindIdx(data.df$Datetime, "LE", chron("06/02/15", "10:07:15", format=c("m/d/y","h:m:s")))

**fVarName()**

Example: return a string with the name(s) of one or more variables in a data.frame.

    data.df <- data.frame(Temp = c(298,300,302),
                          Press = c(101300,101400,101500),
                          H2O = c(1e19,2e19,3e19)))

    str1 <- fVarName(data.df$Temp)
    str2 <- fVarName(data.df["Temp"])
    str3 <- fVarName(data.df[1])
    str4 <- fVarName(data.df[,1])     # currently does not work (*)

    str4 <- fVarName(data.df[c("Temp","H2O")])
    str5 <- fVarName(data.df[c(1:2)])

(*) see issue [#1](/rs028/atmosch-R/issues/1).
