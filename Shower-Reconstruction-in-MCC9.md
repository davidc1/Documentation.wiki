Currently reconstruction lives in the `ubreco` repository of MCC9 in the `showerreco_MCC9` feature branch. The code will be available in `v07_12_00` of `uboonecode`.

### Setup (1t time):

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    setup uboonecode v07_11_00 -q e17:prof
    cd /uboone/app/users/$USER/
    mkdir shrrecomcc9
    export SHRRECOMCC9=/uboone/app/users/$USER/shrrecomcc9
    cd $SHRRECOMCC9
    mrb newDev
    source localProducts_larsoft_v07_11_00_e17_prof/setup
    cd srcs
    mrb g ubreco
    cd ubreco
    git checkout shrreco_MCC9
    cd $MRB_BUILDDIR
    mrb i -j4 # or -j32 if on the uboonebuild01.fnal machine [to be used only for code building, not running analyses]
    mrbslp

### Building small code modifications (when you only modify code from an existing module)

    cd $SHRRECOMCC9/build_slf6.x86_64/ubreco/ubreco/ShowerReco/ShrReco3D
    make install -j

### Code location

    /srcs/ubreco/ubreco/ShowerReco/ShrReco3D

### Running the code on Pandora's pattern recognition output:

    lar -c run_showerreco_pandora.fcl -s /path/to/input.root -o /uboone/data/users/$USER/output.root