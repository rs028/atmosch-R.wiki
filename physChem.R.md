Example: calculate number of moles of a gas

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          Vol=c(20,30,30,10,10))

    df1 <- fGasLaw(data.df$Press, data.df$Vol, "?", data.df$Temp)

***

Example: calculate the rate coefficients of the reactions of Cl with methane and ethane at 285 K

CL + CH4 = CH3 + HCl    :  6.60D-12*EXP(-1240/TEMP)    
CL + C2H6 = C2H5 + HCl  :  8.30D-11*EXP(-100/TEMP)

    data.df <- data.frame(A=c(6.60e-12,8.30e-11), B=c(-1240,-100))
    df1 <- fKBi(data.df$A, data.df$B, 285)

Example: calculate rate coefficients of the reactions of OH with ethene and propene at 285 K

OH + C2H4 + M = C2H4OH + M  
K(zero) = 8.6D-29*(TEMP/300)@-3.1 * [M]  
K(inf) = 9.0D-12*(TEMP/300)@-0.85  
Fc = 0.48

OH + C3H6 + M = C3H6OH + M  
K(zero) = 8.0D-27*(TEMP/300)@-3.5 * [M]  
K(inf) = 3.0D-11*(TEMP/300)@-1.0
Fc = 0.50

    k_zero <- fKBix(c(8.6e-29,8.0e-27), c(300,300), c(-3.1,-3.5), c(0,0), 285)
    k_inf <- fKBix(c(9.0e-12,3.0e-11), c(300,300), c(-0.85,-1.0), c(0,0), 285)
    f_c <- c(0.48,0.50)
    kmt <- fKTer(k_zero, k_inf, f_c, 285, 101300, "iupac")

Example: calculate lifetime of acetylene

    ka <- fKTer(fKBix(5.0e-30,300,-1.5,0,285), c(1e-12,1e-12), 0.37, 285, 101300, "iupac")

    df1 <- fLifeT(ka[1], 1e10)
    df2 <- fLifeT(1e-5, 1)
