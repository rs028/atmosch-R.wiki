**fGasLaw()**

Example: calculate volume of an ideal gas (in m3).

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          Mol=c(2,3,3,1,1))

    df1 <- fGasLaw(data.df$Press, "?", data.df$Mol, data.df$Temp)

**fKBi()**

Example: calculate the rate coefficients of the reactions of Cl with methane and ethane at 285 K.

CL + CH4 -> CH3 + HCl  
K1 = 6.60E-12 * EXP(-1240/TEMP)

CL + C2H6 -> C2H5 + HCl  
K2 = 8.30E-11 * EXP(-100/TEMP)

    data.df <- data.frame(A=c(6.60e-12,8.30e-11), B=c(-1240,-100))

    df1 <- fKBi(data.df$A, data.df$B, 285)

**fKBix()** and **fKTer()**

Example: calculate rate coefficients of the reactions of OH with ethene and propene at 285 K.

OH + C2H4 + M -> C2H4OH + M  
K1(zero) = 8.6E-29 * (TEMP/300)@-3.1 * [M]  
K1(inf) = 9.0E-12 * (TEMP/300)@-0.85  
Fc = 0.48

OH + C3H6 + M -> C3H6OH + M  
K2(zero) = 8.0E-27 * (TEMP/300)@-3.5 * [M]  
K2(inf) = 3.0E-11 * (TEMP/300)@-1.0
Fc = 0.50

    k_zero <- fKBix(c(8.6e-29,8.0e-27), c(300,300), c(-3.1,-3.5), c(0,0), 285)
    k_inf <- fKBix(c(9.0e-12,3.0e-11), c(300,300), c(-0.85,-1.0), c(0,0), 285)
    f_c <- c(0.48,0.50)

    kmt <- fKTer(k_zero, k_inf, f_c, 285, 101300, "iupac")

**fKTer()** and **fLifeT()**

Example: calculate lifetime of acetylene to reaction with OH at 285 K ([OH] = 1e7 molecule cm-3).

    kmt <- fKTer(fKBix(5.0e-30,300,-1.5,0,285), c(1e-12,1e-12), 0.37, 285, 101300, "iupac")

    df1 <- fLifeT(kmt[1], 1.0e7)

**fLifeT()**

Example: calculate lifetime of Cl2 to photolysis.

    df1 <- fLifeT(3.0e-3, 1)

***

The kinetic data used in these examples are taken from the [IUPAC Gas Kinetic Data Evaluation for Atmospheric Chemistry](http://www.atmos-chem-phys.net/6/3625/2006/).
