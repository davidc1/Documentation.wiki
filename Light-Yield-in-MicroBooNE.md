## External references:
1. [Light yield with MuCS, preliminary studies by Aurelien LeBail](https://microboone-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=16810)
2. [First look at MuCS data with MCC9](https://microboone-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=18982)
3. [MuCS tools overview by Matt Bass](https://microboone-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=7070)

## LArSoft code:
The MuCS merger module, responsible for identifying MuCS tracks in the event and labeling them, can be found in the `ubreco` repository: [MuCSTrackTagger_module.cc](https://cdcvs.fnal.gov/redmine/projects/ubreco/repository/revisions/master/entry/ubreco/MuCS/MuCSTrackTagger_module.cc)

### Obtaining PMT gains in LArSoft:
```c++
#include "larcore/Geometry/Geometry.h"
#include "larevt/CalibrationDBI/Interface/PmtGainService.h"
#include "larevt/CalibrationDBI/Interface/PmtGainProvider.h"

const lariov::PmtGainProvider& gain_provider = art::ServiceHandle<lariov::PmtGainService>()->GetProvider();
for (unsigned int i=0; i!= geo->NOpDets(); ++i) {                                                                                                                                                         
    if (geo->IsValidOpChannel(i) && i<32) {                                                                                                                                                                 
      std::cout<<"Channel "<<i <<" "<<gain_provider.Gain(i)<<" "                                                                                                                                            
               <<gain_provider.GainErr(i) <<" "                                                                                                                                                             
               <<gain_provider.ExtraInfo(i).GetStringData("gain_fit_status")<<" "                                                                                                                           
               <<gain_provider.ExtraInfo(i).GetFloatData("amplitude_gain")<<" "                                                                                                                             
               <<gain_provider.ExtraInfo(i).GetFloatData("amplitude_gain_err")<<" "                                                                                                                         
               <<gain_provider.ExtraInfo(i).GetStringData("amplitude_gain_fit_status")<<" "                                                                                                                 
               <<gain_provider.ExtraInfo(i).GetFloatData("pedestal_mean")<<" "                                                                                                                              
               <<gain_provider.ExtraInfo(i).GetFloatData("pedestal_mean_err")<<" "                                                                                                                          
               <<gain_provider.ExtraInfo(i).GetFloatData("pedestal_rms")<<" "                                                                                                                               
               <<gain_provider.ExtraInfo(i).GetFloatData("pedestal_rms_err")<<std::endl;                                                                                                                    
    }                                                                                                                                                                                                       
    else if (geo->IsValidOpChannel(i)) {                                                                                                                                                                    
      std::cout<<"Channel "<<i<<std::endl;                                                                                                                                                                  
    }                                                                                                                                                                                                       
}    
```
Note that the `MODULE_LIBRARIES` field of the `CMakeLists.txt` file in the directory where this code exists must include the library `larevt_CalibrationDBI_IOVData`.

### Obtaining MuCS tagged tracks in LArSoft.
Tracks are tagged by the `MuCSTrackTagger` module by storing an association between a reconstructed track and the `anab::CosmicTag` object. This can be accessed via:

```c++
// grab tracks in event                                                                                                                                                                                   
auto const& trk_h = e.getValidHandle<std::vector<recob::Track> >(fTrackproducer);

// grab cosmic score association (to find MuCS tagged tracks)                                                                                                                                             
art::FindManyP<anab::CosmicTag> trk_ctag_assn_v(trk_h, e, fCTagproducer);

for (size_t t=0; t < trk_h->size(); t++) {
    auto const trk = trk_h->at(t);
    # associated anab::CosmicTag
    const std::vector< art::Ptr<anab::CosmicTag> >& ctag_ptr_v = trk_ctag_assn_v.at(t);
    # if the vector has size == 1 -> the association exists and the track is indeed a MuCS tagged track
    bool isMuCS = ctag_ptr_v.size();
```

### MuCS samples
Samples, stored as SAM datasets for MuCS data can be found on the [MicroBooNE Trigger](https://github.com/davidc1/Documentation/wiki/MicroBooNE-Trigger) wiki-page.

Small data-set currently available (MCC9 reco):
    
    data_mucs_full_stride10_mcc9.0_nov_reco_2d_reco2_slim #10% of MuCS events
    davidc_data_mucs_full_stride10_mcc9.0_nov_reco_2d_reco2_slim_nonempty_stride2 # 5% -> use this sample for devel.

## MuCS Analysis

The `MuCSTrackTagger` module stores a TTree (directory `MuCSTrackTaggerpandora` tree `_tree`) which contains track and PMT information for each track tagged by the MuCS, in addition to run/event number.

```
root [4] tree->Show(0)
======> EVENT:0
 run             = 5368
 sub             = 21
 evt             = 1062
 ntag            = 1
 _trk_len        = 244.053
 _trk_start_x    = 104.161
 _trk_start_y    = 116.647
 _trk_start_z    = 633.417
 _trk_end_x      = 213.803
 _trk_end_y      = -101.173
 _trk_end_z      = 638.255
 _trk_dir_x      = -0.405962
 _trk_dir_y      = 0.912014
 _trk_dir_z      = -0.0585329
 _trk_x_v        = (vector<float>*)0x55824cd27170
 _trk_y_v        = (vector<float>*)0x55824c0f2800
 _trk_z_v        = (vector<float>*)0x55824cf28510
 nflash          = 1
 _flash_pe       = 536.286
 _flash_t        = -1
 _flash_z        = 650.881
 _flash_y        = 6.24876
 _flash_zw       = 100.611
 _flash_yw       = 42.9339
 _gain_v         = (vector<double>*)0x55824cd92d70
 _flash_pe_v     = (vector<double>*)0x55824cd48aa0
 _flash_pe_v_corr = (vector<double>*)0x55824cd11610
```

Files for DATA and MC are available on the MicroBooNE gpvm machines:

    /uboone/data/users/davidc/MCC9/November/MuCS/MuCSTrackTagger_ana_DATA_v2.root
    /uboone/data/users/davidc/MCC9/November/MuCS/MuCSTrackTagger_ana_MC_v2.root

The analysis code is avilable in a [Jupyter notebook](https://github.com/davidc1/Documentation/blob/master/MuCS_LightYield-Tutorial.ipynb)

Tasks for the analysis:
1. Perform PE/cm measurement in data for different run intervals using both gain and non-gain corrected PE measurements.
2. Apply a common threshold to the PE used from each PMT to account for the fact that we don't want the PE spectrum to fall in and out of the threshold of 7 PE applied to the cosmic discriminator. Therefore, requiring that at minimum ~20 PE be recorded in a PMT in order to use that hit for the total PE/cm measurement should be appropriate.