Producing a single-particle sample requires running several fcl files which apply the various stages of simulation/reconstruction: generation, geant4 particle propagation, detector simulation, reconstruction:

MicroBooNE's official production version is uboonecode v06_26_01_01

Specific fcl file for stopping mu+:
/uboone/app/users/davidc1/v06_36_00/job/prod_muplus_michel.fcl

Geant4:
standard_g4_uboone.fcl

Detector simulation:
standard_detsim_uboone.fcl

Reconstruction:
reco_uboone_mcc8.fcl

Fhicl files can all be found in: $MRB_SOURCE/uboonecode/fcl (except for the first one)

You can look at the events on the event-display following the instrucitons [here](https://github.com/davidc1/Documentation/wiki/Using-LArLite-(Corey's)-evd-@-GPVM-on-LArSoft-files).