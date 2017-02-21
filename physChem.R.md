    data.df <- data.frame(Temp=c(275,275,280,290,290),
                          Press=c(101300,101325,101325,101350,101350),
                          Vol=c(20,30,30,10,10))

Example:

    out1 <- fGasLaw(data.df$Press, data.df$Vol, "?", data.df$Temp)
    > out1
    n.Mol
    886.0793
    1329.4470
    1305.7068
    420.3312
    420.3312

Example: calculate the rate coefficients of the reactions of Cl with methane and ethane at 285 K

    % 9.60D-12*EXP(-1350/TEMP) : CL + CH4 = CH3O2 ;
    % 8.10D-11*EXP(-95/TEMP)   : CL + C2H6 = C2H5O2 ;

    reac.df <- data.frame(A=c(6.6e-12,8.3e-11), B=c(-1240,-100))
    out1 <- fKBi(reac.df$A, reac.df$B, 285)

Example: calculate the rate coefficients of the reactions of OH with methane and ethane at 285 K

    % 9.65D-20*TEMP@2.58*EXP(-1082/TEMP) : OH + CH4 = CH3O2 ;
    % 1.52D-17*TEMP@2*EXP(-498/TEMP) : OH + C2H6 = C2H5O2 ;

    reac.df <- data.frame(A=c(9.65e-20,1.52e-17), T=c(1,1), N=c(2.58,2), B=c(-1082,-498))
    out2 <- fKBix(reac.df$A, reac.df$T, reac.df$N, reac.df$B, 285)

Example: 

    % KMT15 : C2H4 + OH = HOCH2CH2O2 ;
    % KMT16 : OH + C3H6 = HYPROPO2 ;

    reac.df <- data.frame()

Example:

    out1 <- fLifeT(k.gas, c.gas)
    out2 <- fLifeT(k.gas, c.gas)
    out3 <- fLifeT(k.gas, c.gas)
