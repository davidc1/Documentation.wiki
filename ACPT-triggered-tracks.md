```
source /grid/fermiapp/products/uboone/setup_uboone.sh
setup uboonecode v08_00_00_07 -q e17:prof
# cd to local repo
source localProductx.../setup

````

Space-Charge calibartion on slide 9-10 of [DocDB 21052](https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=21052&filename=uBooneYoungTutorial_calibration.pdf&version=2)

How to get files to run on:

```
-bash-4.1$ samweb list-definition-files prod_extbnb_optfilter_mcc9.0_reco2_lite_G1 > files.list; tail -n 1 files.list; rm files.list;
PhysicsRun-2018_3_21_13_57_11-0015676-00098_20190119T070126_ext_bnb_1_20190130T075731_optfilter_20190217T182953_reco1_postwcct_20190218T103802_reco2_lite.root
-bash-4.1$ samweb locate-file PhysicsRun-2018_3_21_13_57_11-0015676-00098_20190119T070126_ext_bnb_1_20190130T075731_optfilter_20190217T182953_reco1_postwcct_20190218T103802_reco2_lite.root
enstore:/pnfs/uboone/data/uboone/recolite/prod_v08_00_00_01/data_extbnb_reco1_mcc9/extbnb_G1/00/01/56/76(508@vr0678m8)
```

example file:

`/pnfs/uboone/data/uboone/recolite/prod_v08_00_00_01/data_extbnb_reco1_mcc9/extbnb_G1/00/01/56/76/PhysicsRun-2018_3_21_13_57_11-0015676-00098_20190119T070126_ext_bnb_1_20190130T075731_optfilter_20190217T182953_reco1_postwcct_20190218T103802_reco2_lite.root`

LArSoft module in `srcs/ubreco/ubreco/T0Reco`
fhicl file is `run_acpttrig.fcl`

To run:

`lar -c run_acpttrig.fcl -s PATH_TO_FILE.root`

To make source code changes and build:

```
# make changes
cd build_slf6.x86_64/ubreco/ubreco/T0Reco/
make install -j
```

Submit jobs:

make a tar-ball: `make_tar_uboone.sh -d localXXX/ local.tar`
Move your tar file to, e.g. `/pnfs/uboone/resilient/users/vbasque/job/v08_00_00_07/local.tar`
xml file is needed to submit jobs, e.g.
`/uboone/app/users/vbasque/test_new_version_with_space_charge_file_actually_there/job/grid_acpttrig.xml`

To submit:

`project.py --xml grid_acpttrig.xml --stage acpttrig --submit`

### Obtaining files without the common optical filter

job xml: `/uboone/app/users/davidc/trigvalidation/job/data_bnb_ext_reco1_mcc9new.xml`

Dataset: `prod_extbnb_swizzle_crt_inclusive_v6_G1` 

dataset 1: `prod_extbnb_swizzle_crt_inclusive_v6_G1_recur_davidc_20190306200031_limit_500`
dataset 2: `prod_extbnb_swizzle_crt_inclusive_v6_G1_recur_davidc_20190307075230_limit_500`
dataset 3: `prod_extbnb_swizzle_crt_inclusive_v6_G1_recur_davidc_20190307154219_limit_500`

POMS campaign: https://pomsgpvm01.fnal.gov/poms/campaign_stage_info?campaign_stage_id=3026