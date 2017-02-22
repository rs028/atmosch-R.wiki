Example: calculate number of moles of a gas

    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          Vol=c(20,30,30,10,10))

    df1 <- fGasLaw(data.df$Press, data.df$Vol, "?", data.df$Temp)

***

Example: calculate the rate coefficients of the reactions of Cl with methane and ethane at 285 K

% 9.60D-12*EXP(-1350/TEMP) : CL + CH4 = CH3O2 ;  
% 8.10D-11*EXP(-95/TEMP)   : CL + C2H6 = C2H5O2 ;

    data.df <- data.frame(A=c(9.6e-12,8.1e-11), B=c(-1350,-95))
    df1 <- fKBi(data.df$A, data.df$B, 285)

Example: calculate the rate coefficients of the reactions of OH with methane and ethane at 285 K

% 9.65D-20*TEMP@2.58*EXP(-1082/TEMP) : OH + CH4 = CH3O2 ;  
% 1.52D-17*TEMP@2*EXP(-498/TEMP) : OH + C2H6 = C2H5O2 ;

    data.df <- data.frame(A=c(9.65e-20,1.52e-17), T=c(1,1), N=c(2.58,2), B=c(-1082,-498))
    df1 <- fKBix(data.df$A, data.df$T, data.df$N, data.df$B, 285)

Example: calculate rate coefficients of the reactions of OH with ethylene and acetylene at 285 K

OH + C2H4 + M = C2H4OH + M  
K(zero) = 8.6D-29*(TEMP/300)@-3.1 * [M]  
K(inf) = 9.0D-12*(TEMP/300)@-0.85  
Fc = 0.48

OH + C2H2 + M = C2H2OH + M  
K(zero) = 5.0D-30*(TEMP/300)@-1.5 * [M]  
K(inf) = 1.0D-12  
Fc = 0.37


    k_zero <- fKBix(c(8.6e-29, 5.0e-30), c(300, 300), c(-3.1, -1.5), c(0, 0), 285)
    k_inf <- fKBix(c(9.0e-12, 1.0e-12), c(300, 1), c(-0.85, 0), c(0, 0), 285)
    f_c <- c(0.48, 0.37)
    kmt <- fKTer(k_zero, k_inf, f_c, 285, 101300, "iupac")

Example: calculate lifetime

    ka <- fKTer(fKBix(5e-30,300,-1.5,0,285), 1e-12, fAirND(285,101325)$M, 0.37, "iupac")

    df1 <- fLifeT(ka[1], 1e10)
    df2 <- fLifeT(1e-5, 1)
