Working off of branch `feature/feature_davidc_trigvalidation` in `ubreco` branched from `v08_00_00_07`

### Beam timiing: use DAQ samples stored in SAM def `prod_daq_hist_swizzle_crt_inclusive_v7`

### PMT gain validation:

Current samples live in:

    /pnfs/uboone/scratch/users/davidc/v08_00_00_07/trigvalidation/0303/prod_notpc_swizzle_crt_inclusive_v6a/v00/

They are produced from the module `srcs/ubreco/ubreco/UBFlashFinder/TriggerValidation_module.cc` and have TTrees in the subfolder `trigvalidation` that contain the following information:

```c++
  _pulse_tree = tfs->make<TTree>("pulse_tree","One entry per recorder pulse");
  _pulse_tree->Branch ("_run",&_run,"run/I");
  _pulse_tree->Branch("_sub",&_sub,"sub/I");
  _pulse_tree->Branch("_evt",&_evt,"evt/I");
  _pulse_tree->Branch("_time_low" ,&_time_low ,"time_low/i" );
  _pulse_tree->Branch("_time_high",&_time_high,"time_high/i");
  _pulse_tree->Branch("_ch", &_ch, "ch/I" );
  _pulse_tree->Branch("_time",        &_time,        "time/F"        );
  _pulse_tree->Branch("_gain_amp",    &_gain_amp,    "gain_amp/F"    );
  _pulse_tree->Branch("_gain_area",   &_gain_area,   "gain_area/F"   );
  _pulse_tree->Branch("_pe",          &_pe,          "pe/F"          );
  _pulse_tree->Branch("_pe_amp_raw",  &_pe_amp_raw,  "pe_amp_raw/F"  );
  _pulse_tree->Branch("_pe_amp_gain", &_pe_amp_gain, "pe_amp_gain/F" );
  _pulse_tree->Branch("_pe_area_raw", &_pe_area_raw, "pe_area_raw/F" );
  _pulse_tree->Branch("_pe_area_gain",&_pe_area_gain,"pe_area_gain/F");
  _pulse_tree->Branch("_largest_pe",  &_largest_pe,  "largest_pe/F"  );

```

