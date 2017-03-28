Example: 

    fVarName(var.dat)

Example: convert a list of date/time strings in a [chron](https://cran.r-project.org/web/packages/chron/index.html) vector and find the date/time immediately before a given date/time.

    dt.str <- c("01.01.15 12:00","01.02.15 12:00","01.03.15 12:00",
                "01.04.15 12:00","01.05.15 12:00","01.06.15 12:00",
                "01.07.15 12:00","01.08.15 12:00","01.09.15 12:00",
                "01.10.15 12:00","01.11.15 12:00","01.12.15 12:00")

    dt.chr <- fChronStr(dt.str, "d.m.y h:m")

    a1 <- fFindIdx(dt.chr, "LE", chron("04/15/15", "18:30:00", format=c("m/d/y","h:m:s")))
    dt.chr[a1]