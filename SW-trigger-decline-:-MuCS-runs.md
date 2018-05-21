Files are:

    prod_mucs_anatree_inclusive_v5_full.root
    prod_mucs_anatree_inclusive_v6_full.root

Variables of interest are stored in the "anatree" TTree within these files.

Both ROOT files contain similar information. They have information for each event:

- run, subrun, event, evttime (unix time).

As well as arrays which contain information on the flashes and tracks in each event.


The number of flashes is given by the "no_flashes" variable. The number of tracks by the "ntracks_pandoraCosmic" variable.

Flashes are associated with several arrays. Of interest are:
flash_time: time of flash in microseconds w.r.t. trigger. MuCS flashes occur with a flash time between -1.0 and -08 us.
flash_pe: number of recorded PEs for the flash in the entire  PMT array.

Tracks are associated with the following arrays:

A flag for whether the track was tagged as associated to the MuCS counter system:
trkcosmictype_tagger_pandoraCosmic: equal to -1 if MuCS-tagged. -9999 otherwise. We are interested only in tracks for which this variable is -1.

Track enter/exit information, in centimeters.
Track entering position: trkstartx_pandoraCosmic, trkstarty_pandoraCosmic, trkstartz_pandoraCosmic.
Track exiting position: trkendx_pandoraCosmic, trkendy_pandoraCosmic, trkendz_pandoraCosmic.

As a first goal, we should produce:

- a timing distribution of flash_times, to observe the spike at [-1.0, -0.8] us associated with MuCS tracks.
- For all events which have a flash consistent with the timing constraint above, we want to select the track which has the flag "trkcosmictype_tagger_pandoraCosmic" set to -1. For this track, we can measure the track length as the 3D distance between start- and end-points. We can then study the track length / flash PE, for the selected flash and track, as a function of "evttime".

Below is an example script which accesses information associated to these tracks. Not all of the code listed is relevant. In the example below, "trackkalmanhit" should be replaced with "pandoraCosmic".

![mucs](http://www.nevis.columbia.edu/~dcaratelli/showandtell/example_mucs.png)