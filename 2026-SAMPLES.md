### First Time Setup on GPVMs

Useful references: https://scisoft.fnal.gov/

```
/cvmfs/uboone.opensciencegrid.org/bin/shell_apptainer.sh -i /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:jsl
source /grid/fermiapp/products/uboone/setup_uboone.sh
setup uboonecode v10_04_07_13 -q e26:prof
cd /exp/uboone/app/users/$USER/
mkdir WORKAREA
cd WORKAREA
mrb newDev
source localProducts_<version>/setup
cd srcs
mrb g -t UBOONE_SUITE_v10_04_07_13 ubana
source localProducts_<version>/setup
cd $MRB_BUILDDIR
mrbsetenv
mrb i -j4
mrbslp
```

# Starting from the 2nd time

```
/cvmfs/uboone.opensciencegrid.org/bin/shell_apptainer.sh -i /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:jsl
source /grid/fermiapp/products/uboone/setup_uboone.sh
setup uboonecode v10_04_07_13 -q e26:prof
cd /exp/uboone/app/users/$USER/
mkdir WORKAREA
cd WORKAREA
source local<version>/setup
mrbsetenv
mrbslp
```
