### MicroBooNE trigger rate measurement w/ ACPT tagged tracks

Technical details for the ACPT trigger tagger are [here](https://github.com/davidc1/Documentation/wiki/ACPT-triggered-tracks).

Goal is to measure the pass-rate for the MicroBooNE common-optical-filter as a function of deposited energy in the detector. The common optical filter saves in the event record its performance in the data-product [`uboone::UbooneOpticalFilter`](https://cdcvs.fnal.gov/redmine/projects/ubobj/repository/revisions/master/entry/ubobj/Optical/UbooneOpticalFilter.h).

Current ACPT-trigger selection available at `/uboone/app/users/davidc/v08_00_00_04/srcs/ubreco/ubreco/T0Reco/ACPTtrig_module.cc` which is run via:

    /uboone/app/users/davidc/v08_00_00_04/job/grid_acpttrig.xml

With output NTuples going to:

    /uboone/data/users/davidc/acpttrig/

### MCC9 trigger validation:

Webpage [here](https://github.com/davidc1/Documentation/wiki/Trigger-Validation-for-MCC9).

### MuCS samples:

MuCS samples are available on the [MCC9 wiki page](https://cdcvs.fnal.gov/redmine/projects/uboone-physics-analysis/wiki/MCC9_Beta_Samples_#Tag-1-Release-MCC9-beta-1).

MC files (on scratch!):

    /pnfs/uboone/scratch/users/davidc/v07_11_00/mucssimulation/

Definition:

    data_mucs_run3_dev_mcc9_beta1_oct_reco_2d_reco2

Code development currently in v07_08_00:

    /uboone/app/users/davidc/v07_08_00/

Datasets:

    prod_mucs_swizzle_inclusive_v3 -> run1 671k
    prod_mucs_swizzle_inclusive_v4 -> run2 360k
    prod_mucs_swizzle_crt_inclusive_v6 -> run3 284k
    prod_mucs_swizzle_crt_inclusive_v7 -> run4 17k

The OR of these datasets, and a decimated version (x10) can be found at:

    davidc_mucs_all
    davidc_mucs_all_stride10

MCC9 reco sample:

    data_mucs_full_stride10_mcc9.0_nov_reco_2d_reco2_slim
    davidc_data_mucs_full_stride10_mcc9.0_nov_reco_2d_reco2_slim_nonempty_stride2

Also at:

    https://microboone-exp.fnal.gov/at_work/AnalysisTools/data/ub_datasets_mcc9.0.html

Alternatively:

    samweb create-definition davidc_mucs_full "file_type data and data_tier raw and ub_project.stage mergemucs"
    davidc_mucs_full
    samweb list-definition-files --summary davidc_mucs_full
    File count:	97991
    Total size:	48018661519488
    Event count:	1178558

    samweb create-definition davidc_mucs_full_stride10 "defname : davidc_mucs_full with stride 10"
    davidc_mucs_full_stride10
    samweb list-definition-files --summary davidc_mucs_full_stride10
    File count:	9800
    Total size:	4789245168294
    Event count:	117577

    samweb create-definition davidc_mucs_full_stride100 "defname : davidc_mucs_full_stride10 with stride 10"
    davidc_mucs_full_stride100
    samweb list-definition-files --summary davidc_mucs_full_stride100
    File count:	980
    Total size:	477902935879
    Event count:	11724

### Documentation:

* [PMT mapping @ DocDB 7555](https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=7555&filename=PMT%20Channel%20Map%20-%20DEC2015%203FEM%20-%20Sheet1.pdf&version=2)

Tasks:

1. Update MuCS reconstruction for MCC9. A branch in the ubreco [repository](https://cdcvs.fnal.gov/redmine/projects/ubreco/repository?utf8=%E2%9C%93&rev=feature%2Fdavidc_MuCSReco_MCC9) is being used for this.
2. Check beam window within SWt window for all time and assess systematic on POT