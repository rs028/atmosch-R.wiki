**fRead_Thermo()**

Read a data file from the 49i O3 monitor, logged with TeraTerm (streaming mode):

    df3 <- fRead_Thermo("../test_files/", "thermo_49i.dat", "49i")

Read a data file from the 42iTL NOx monitor, logged using the iPort software:

    df2 <- fRead_Thermo("../test_files/", "iport_42iTL.dat", "iport")