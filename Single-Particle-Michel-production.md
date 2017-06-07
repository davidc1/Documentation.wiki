Producing a single-particle sample requires running several fcl files which apply the various stages of simulation/reconstruction: generation, geant4 particle propagation, detector simulation, reconstruction:

Specific fcl file for stopping mu+:
/uboone/app/users/davidc1/v06_36_00/job/prod_muplus_michel.fcl

Geant4:
standard_g4_uboone.fcl

Detector simulation:
standard_detsim_uboone.fcl

Reconstruction:
reco_uboone_mcc8.fcl

Fhicl files can all be found in: $MRB_SOURCE/uboonecode/fcl (except for the first one)