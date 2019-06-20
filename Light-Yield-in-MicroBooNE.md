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

### PMT mapping

```
OpChannel 0 @ [x,y,z] -> [-11.6415, 55.313, 951.861 ]
OpChannel 1 @ [x,y,z] -> [-11.8345, 55.822, 911.065 ]
OpChannel 2 @ [x,y,z] -> [-11.4175, 27.607, 989.712 ]
OpChannel 3 @ [x,y,z] -> [-12.1765, -0.722, 865.599 ]
OpChannel 4 @ [x,y,z] -> [-11.4545, -28.625, 990.356 ]
OpChannel 5 @ [x,y,z] -> [-11.7755, -56.514, 951.865 ]
OpChannel 6 @ [x,y,z] -> [-12.0585, -56.309, 911.939 ]
OpChannel 7 @ [x,y,z] -> [-12.5405, 55.625, 751.884 ]
OpChannel 8 @ [x,y,z] -> [-12.6615, 55.8, 711.073 ]
OpChannel 9 @ [x,y,z] -> [-12.3045, -0.502, 796.208 ]
OpChannel 10 @ [x,y,z] -> [-12.6245, -0.051, 664.203 ]
OpChannel 11 @ [x,y,z] -> [-12.6045, -56.284, 751.905 ]
OpChannel 12 @ [x,y,z] -> [-12.6125, -56.408, 711.274 ]
OpChannel 13 @ [x,y,z] -> [-12.8735, 55.822, 540.929 ]
OpChannel 14 @ [x,y,z] -> [-12.9835, 55.771, 500.134 ]
OpChannel 15 @ [x,y,z] -> [-12.6515, -0.549, 585.284 ]
OpChannel 16 @ [x,y,z] -> [-12.6185, -0.875, 453.096 ]
OpChannel 17 @ [x,y,z] -> [-12.6205, -56.205, 540.616 ]
OpChannel 18 @ [x,y,z] -> [-12.5945, -56.323, 500.221 ]
OpChannel 19 @ [x,y,z] -> [-13.1865, 54.693, 328.212 ]
OpChannel 20 @ [x,y,z] -> [-13.4175, 54.646, 287.976 ]
OpChannel 21 @ [x,y,z] -> [-13.0855, -0.706, 373.839 ]
OpChannel 22 @ [x,y,z] -> [-13.1505, -0.829, 242.014 ]
OpChannel 23 @ [x,y,z] -> [-12.6485, -57.022, 328.341 ]
OpChannel 24 @ [x,y,z] -> [-13.0075, -56.261, 287.639 ]
OpChannel 25 @ [x,y,z] -> [-13.3965, 55.249, 128.354 ]
OpChannel 26 @ [x,y,z] -> [-13.5415, 55.249, 87.7605 ]
OpChannel 27 @ [x,y,z] -> [-13.4345, 27.431, 51.1015 ]
OpChannel 28 @ [x,y,z] -> [-13.4415, -0.303, 173.743 ]
OpChannel 29 @ [x,y,z] -> [-13.1525, -28.576, 50.4745 ]
OpChannel 30 @ [x,y,z] -> [-13.2784, -56.203, 128.18 ]
OpChannel 31 @ [x,y,z] -> [-13.2375, -56.615, 87.8695 ]
```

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