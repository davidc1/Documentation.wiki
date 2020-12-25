5E19 Reco1 input:

```
samweb create-definition LowThreshold5E19 " defname: prod_bnb_optfilter_mcc9.0_reco1_C1 and isparentof: (defname: data_bnb_mcc9.1_v08_00_00_25_reco2_C1_beam_good_reco2_5e19)"
```

Run1 C EXT input (from https://microboone-exp.fnal.gov/at_work/AnalysisTools/data/ub_datasets_reco1.html):
```
prod_extbnb_optfilter_mcc9.0_reco1_C1
prod_extbnb_optfilter_mcc9.0_reco1_C2
```

Event filter:

```
larevt/v08_01_00_05d/source/larevt/Filters/EventFilter_module.cc

larevt/v08_01_00_05d/job/filters.fcl
```