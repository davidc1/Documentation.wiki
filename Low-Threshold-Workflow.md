Generation stage:

The first step needed is to generate the list of events you want to simulate. This requires using the HEPEVT format to produce a text file containing the desired particles

To generate a HEPEVT file list, one needs to simulate the kinematics and position of particles for each event. An example for how to generate these events for randomly distributed electrons (in position in the MicroBooNE TPC, and in energy from 0-3 MeV) is available here:
[HEPEVT-ELECTRONS.ipynb](https://github.com/davidc1/Documentation/blob/master/HEPEVT-ELECTRONS.ipynb)

Once the HEPEVT files are available, they need to be formatted in a way that allows for grid submissions so that we can generate high-statistics samples. The output of this process should look something like what is in the folder below:

`/pnfs/uboone/resilient/users/davidc/HEPEVT/electrons/`

Once the input HEPEVT files are ready, the LArSoft generation can start.

Reminder for GPVM setup:
1. Setup the SL7 container on the gpvm: `/cvmfs/uboone.opensciencegrid.org/bin/shell_apptainer.sh`
2. Setup MicroBooNE's MCC9 environment: `source /grid/fermiapp/products/uboone/setup_uboone_mcc9.sh`
3. Setup the `uboonecode` version required: `setup uboonecode v08_00_00_XX -q e17:prof` with `XX` equal to the version needed.