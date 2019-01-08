## Repository and Analysis Code:

[GammaCatcher](https://cdcvs.fnal.gov/redmine/projects/ubreco/repository?utf8=%E2%9C%93&rev=feature%2Fdavidc_gammacatcher)

### Setup (1st time):

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    setup uboonecode v07_11_00 -q e17:prof
    cd /uboone/app/$USER/
    mkdir gammacatcher
    export GAMMACATCHER=/uboone/app/$USER/gammacatcher
    cd $GAMMACATCHER
    mrb newDev
    source localProducts_larsoft_v07_11_00_e17_prof/setup
    cd srcs
    mrb g ubreco
    cd ubreco
    git checkout feature/davidc_gammacatcher
    cd $MRB_BUILDDIR
    mrb i -j4 # or -j32 if on the uboonebuild01.fnal machine [to be used only for code building, not running analyses]
    mrbslp

### Setup (2+ time):

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    setup uboonecode v07_11_00 -q e17:prof
    export GAMMACATCHER=/uboone/app/$USER/gammacatcher
    cd $GAMMACATCHER
    source localProducts_larsoft_v07_11_00_e17_prof/setup
    mrbsetenv
    mrb i -j32
    mrbslp

### Building small code modifications (when you only modify code from an existing module)

    cd $GAMMACATCHER/build_slf6.x86_64/ubreco/ubreco/GammaCatcher
    make install -j

### Example module:

Located in GammaCatcher/Analysis/ExampleAna_module.cc. Can be run via:

    lar -c $GAMMACATCHER/srcs/ubreco/ubreco/GammaCatcher/run_cosmicremoval.fcl -s ArtRootFile.root

This creates an output root file `cosmicremoval_ana.root` with a TTree in `exampleana/_tree`.

To create your own module, follow instructions [here](https://github.com/davidc1/Documentation/wiki/Create-new-LArSoft-Module).

## [Event display instructions](https://cdcvs.fnal.gov/redmine/projects/uboone-physics-analysis/wiki/Gallery_Event_Display_-_How_To)

## Where to find the data!

MicroBooNE SAM definitions on the [AT page](https://microboone-exp.fnal.gov/at_work/AnalysisTools/data/ub_datasets_mcc8.html)
Specific definitions of interest to us are:

    prod_reco_optfilter_bnb_ccinclusive_v15_unblind_mcc8  # CCinclusive on data
    prod_reco_optfilter_bnb_ccpi0_v14_unblind_mcc8  # CCpi0

To find files associated with these definitions [these](https://github.com/davidc1/Documentation/wiki/Finding-LArSoft-artROOT-files-w--SAM) instructions may be helpful.

## Grabbing the CCinclusive neutrino candidate vertex and muon

This is done in the module GammaCatcher/Analysis/LoadCCVertex_module.cc

## Notes

### Notes 16/11:

- MARLEY for simulation / measurement of efficiency. (throw out the prompt electron)