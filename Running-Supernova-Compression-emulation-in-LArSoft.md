To run the supernova zero-suppression emulation within LArSoft's uboonecode repository you will need to setup uboonecode, make sure the `SNStreamSim` modules are compiled, and then use the available fhicl files on data or MC.

From the gpvm machines or uboonebuild01 setup uboonecode v06_36_00 (or later):

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    setup uboonecode v06_36_00 -q e14:prof 

Now create a new uboonecode local repository:

    mkdir /uboone/app/users/$USER/v06_36_00
    cd /uboone/app/users/$USER/v06_36_00
    mrb newDev
    source localProducts_larsoft_v06_36_00_e14_prof/setup
    cd $MRB_SOURCE
    mrb g uboonecode

Next make some changes to the repository to build the Michel modules. From the file $MRB_SOURCE/uboonecode/uboone/CMakeLists.txt un-comment the line `add_subdirectory(SNStreamSim)`.

Now you are ready to build:

    cd $MRB_BUILDDIR
    mrbsetenv
    mrb i -j32 [-j4 on gpvm]
    mrbslp

You are now ready to run:

    cd $MRB_SOURCE/uboonecode/uboone/SNStreamSim/
    lar -c run_compression.fcl -s $INPUT_FILE

Input file must be artroot larsoft file with the correct data-products (RawDigit produced by producer daq). To find out how to check if your input file has the correct data-products you can use the the [larsoft eventdump](https://github.com/davidc1/Documentation/wiki/Finding-what-data-is-available-in-your-LArSoft-root-file-w--eventdump).