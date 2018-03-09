Setup:

on gpvm machines:

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    setup uboonecode  v06_26_01_11 -q e10:prof
    
setup local v06_26_01_11 repository. See details at this link: [getting started with LArSoft](https://cdcvs.fnal.gov/redmine/projects/uboonecode/wiki/Uboone_guide)

1st time: 

    cd srcs/uboonecode/uboone/
    git clone https://github.com/davidc1/GammaCatcher
    cd GammaCatacher
    git checkout develop
    emacs ../CMakeLists.txt
    add line: add_subdirectory(GammaCatcher)

to build (1st time):

    cd $MRB_BUILDDIR
    mrbsetenv
    mrb i -j
    mrbslp

to recompile after having made changes to already existing modules:

    cd $MRB_BUILDDIR/uboonecode/uboone/GammaCatcher
    make install -j

What is in the GammaCatcher repository?

* HitMaker_module.cc : a module to reconstruct 2D hits based on noise-filtered waveforms. Allows to reconstruct hits with lower thresholds then those applied in our standard reconstruction.
* CosmicFilter_module.cc : removes from hit list those associated to cosmic tracks, in order to isolate EM backgrounds only.
* ProximityClustering_module.cc : a module to create 2D clusters based on hit proximity. Easy method to identify contiguous energy deposits by the same particle.
* CCVertex_module.cc : a module that takes the output of an already processed neutrino reconstruction filter and creates a neutrino vertex object.
* PhotonAna_module.cc and NeutrinoGammas_module.cc : both do some analysis. Currently rudimentary.

To run proximity clustering:

lar -c run_proximityclustering.fcl -s INPUTFILE