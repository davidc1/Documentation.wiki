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

### Running NTuple Maker Code

MCC9 SURPRISE samples are documented here: https://cdcvs.fnal.gov/redmine/projects/uboone-physics-analysis/wiki/MCC910_Samples

Fhicl files to run NTuple production:
[run_neutrinoselectionfilter_wiremod_run4_overlay_cc0pinp.fcl](https://github.com/uboone/ubana/blob/develop/ubana/searchingfornues/Selection/job/run_neutrinoselectionfilter_wiremod_run4_overlay_cc0pinp.fcl)

```
lar -c run_neutrinoselectionfilter_wiremod_run4_overlay_cc0pinp.fcl -s /PATH/TO/INPUT.root -n -1
```

