## 10/12

Setup:

```
/cvmfs/uboone.opensciencegrid.org/bin/shell_apptainer.sh
source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
setup uboonecode v10_00_01 -q e26:prof
```

Need to set up local uboonecode with these repositories:
```
ubreco -> feature/cerati-NuGraphMCC10
ubana -> feature/cerati-NuGraphMCC10
uboonedata -> feature/davidc_nugraph
uboonecode -> feature/cerati-NuGraphMCC10
```

After building the code, need to make a local tar ball, e.g.:
```
make_tar_uboone.sh -d localProducts_larsoft_v10_00_01_e26_prof/ /pnfs/uboone/resilient/users/davidc/jobs/v10_00_01/local.tar
```

## OLD

ubreco git branch: `davidc_nugraph_showerreco`

Giuseppe's files: `/pnfs/uboone/persistent/users/cerati/NuGraph-uboone-mcc9/`
David's reco showers & NTuples: `pnfs/uboone/persistent/users/davidc/NuGraph/`

Setup:
```
/cvmfs/uboone.opensciencegrid.org/bin/shell_apptainer.sh
source /grid/fermiapp/products/uboone/setup_uboone_mcc9.sh
setup uboonecode v08_00_00_82 -q e17:prof
```

Step 1: save shower hits and pandora vertex:

`lar -c run_nugraphshowerhits.fcl -s /pnfs/uboone/persistent/users/cerati/NuGraph-uboone-mcc9/nues-500files_0.root`