Generation stage:

The first step needed is to generate the list of events you want to simulate. This requires using the HEPEVT format to produce a text file containing the desired particles

To generate a HEPEVT file list, one needs to simulate the kinematics and position of particles for each event. An example for how to generate these events for randomly distributed electrons (in position in the MicroBooNE TPC, and in energy from 0-3 MeV) is available here:
[HEPEVT-ELECTRONS.ipynb](https://github.com/davidc1/Documentation/blob/master/HEPEVT-ELECTRONS.ipynb)

Once the HEPEVT files are available, they need to be formatted in a way that allows for grid submissions so that we can generate high-statistics samples. The output of this process should look something like what is in the folder below:

`/pnfs/uboone/resilient/users/davidc/HEPEVT/electrons/`

