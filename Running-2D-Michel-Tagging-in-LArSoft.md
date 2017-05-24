To run the 2D Michel tagging set of algorithms within LArSoft's uboonecode repository you will need to setup uboonecode, make sure the Michel reconstruction modules are compiled, and then use the available fhicl files on data or MC that has been run through the reco2 reconstruction stage:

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

Next make some changes to the repository to build the Michel modules. From the file $MRB_SOURCE/uboone/uboonecode/CMakeLists.txt un-comment the line `add_subdirectory(MichelReco)`.

Now you are ready to build:

    cd $MRB_BUILDDIR
    mrbsetenv
    mrb i -j32 [-j4 on gpvm]
    mrbslp

You are now ready to run:

    cd $MRB_SOURCE/uboonecode/uboone/MichelReco/
    lar -c run_michelrecodriver.fcl -s $INPUT_FILE

Input file must be artroot larsoft file with the correct data-products (gaushit hits and pandoraCosmic clusters). To find out how to check if your input file has the correct data-products you can use the the [larsoft eventdump](https://github.com/davidc1/Documentation/wiki/Finding-what-data-is-available-in-your-LArSoft-root-file-w--eventdump).