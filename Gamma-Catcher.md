Repository:

https://cdcvs.fnal.gov/redmine/projects/ubreco/repository?utf8=%E2%9C%93&rev=feature%2Fdavidc_gammacatcher

Setup (1t time):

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
    git checkout feature/davidc_gammacatcher
    cd $MRB_BUILDDIR
    mrb i -j32
    mrbslp

Setup (2+ time):

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    setup uboonecode v07_11_00 -q e17:prof
    export GAMMACATCHER=/uboone/app/$USER/gammacatcher
    cd $GAMMACATCHER
    source localProducts_larsoft_v07_11_00_e17_prof/setup
    mrbsetenv
    mrb i -j32
    mrbslp

Building small code modifications (when you only modify code from an existing module)

    cd $GAMMACATCHER/build_slf6.x86_64/ubreco/ubreco/GammaCatcher
    make install -j

To create your own module, follow instructions [here](https://github.com/davidc1/Documentation/wiki/Create-new-LArSoft-Module).

Event display:

https://cdcvs.fnal.gov/redmine/projects/uboone-physics-analysis/wiki/Gallery_Event_Display_-_How_To

Data:

https://microboone-exp.fnal.gov/at_work/AnalysisTools/data/ub_datasets_mcc8.html

Notes:

- MARLEY for simulation / measurement of efficiency. (throw out the prompt electron)