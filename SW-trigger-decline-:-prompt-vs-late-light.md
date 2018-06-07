This analysis concerns the study of promt-to-late light ratio as a function of time in MicroBooNE PMT data.

Datasets are available here:

    /pnfs/uboone/scratch/users/davidc/v06_74_00/pmtana/0531/prod_extbnb_swizzle_inclusive_v3/v1/*/reco_stage_1_hist.root
    /uboone/data/users/davidc/SUMMER18/swtrigger/summedwf_v3.root (hadd)

And they contain the following TTree (within the opdetana directory):

    root [6] wfsum_1_tree->Show(0)
    ======> EVENT:0
     run             = 7498
     subrun          = 171
     event           = 8551
     ettime          = 1.47292e+09
     wf_sum          = (vector<int>*)0x20a32f0
     wf_max          = (vector<int>*)0x20c4b50

The wf_sum vector is a 1,500 sample waveform, as shown below, of EXT-BNB triggered events. These events are required to have some light activity in the time-tick range between 194 and 306 time-ticks. The wf_max vector contains 32 entries, one per PMT, and stored the maximum ADC for a given PMT in the event.

![extbnbwf](http://www.nevis.columbia.edu/~dcaratelli/showandtell/extbnbwf.png)

Suggested analysis strategy:

* Only consider events for which no PMT saturates, as this may bias the prompt-late light ratio measurement. The max ADC is 4095. Require that each entry of wf_max be below ~3900 ADC.
* Filter events that have too much noise before the beam-window which starts at time-tick 194. Calculate the RMS for samples up to 194, and based on the distribution find an appropriate cut.
* Find the peak of the light pulse in the 194-306 range. Once you find this peak, integrate the charge in the 5 ticks preceding and 5 following the peak value. This can be considered the prompt signal. Keeping track of the peak value as well may be useful.
* Integrate the signal from the peak of the distribution up to ~10 us after this peak. This will be the prompt + late light signal.
* Look at prompt to prompt+late light signal ratio vs. event time.


Technical details for datasets:

Definitions of interest:

    -bash-4.1$ samweb list-definition-files --summary prod_extbnb_swizzle_inclusive_v3
    File count:	 59725
    Total size:	 123647639902024
    Event count: 2968312
    -bash-4.1$ samweb list-definition-files --summary prod_extbnb_swizzle_inclusive_v4
    File count:	 136813
    Total size:	 227526136108217
    Event count: 5937997
    -bash-4.1$ samweb list-definition-files --summary prod_extbnb_swizzle_inclusive_v5
    File count:	 119173
    Total size:	 185162318163924
    Event count: 4862217

Stride 10 definitions:

    davidc_prod_extbnb_swizzle_inclusive_v3_stride10
    davidc_prod_extbnb_swizzle_inclusive_v4_stride10
    davidc_prod_extbnb_swizzle_inclusive_v5_stride10

Stride 100 definitions:

    davidc_prod_extbnb_swizzle_inclusive_v3_stride100
    davidc_prod_extbnb_swizzle_inclusive_v4_stride100
    davidc_prod_extbnb_swizzle_inclusive_v5_stride100