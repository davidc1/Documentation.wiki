For submitting grid jobs for larsoft a tutorial can be found [here](https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/User_guide) with a more general page with background information [here](https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/MicroBooNE_Reco_Processing_Example_MCC8).

If any of these instructions are unclear please provide feedback.


SUBMISSION:

make tar file:

    make_tar_uboone.sh -d localProducts_larsoft_v05_04_00_e9_prof/ local.tar

project.py:

    project.py --xml NAME.xml --stage STAGE --submit (--clean to remove dirs)

check status:
     jobsub_q --user=USERID

### prestaging
    samweb prestage-dataset

### certificates:
    kx509
    voms-proxy-init -noregen -rfc --voms fermilab:/fermilab/uboone/Role=Analysis

### JOBSUB:

Get info on specific job:

    jobsub_q --better-analyze --jobid=JOBID

Remove held jobs:

    jobsub_rm -G $EXPERIMENT --constraint '(JobStatus=?=5)&&(Owner=?="davidc")'


Fetch job log:

    jobsub_fetchlog --jobid=JOBID

### [Recursive datasets](https://cdcvs.fnal.gov/redmine/projects/uboonecode/wiki/Prod_recur).

### Other debugging:

[all job catalog](http://samweb.fnal.gov:8480/station_monitor/uboone/stations/uboone/projects)

[fifemon](https://fifemon.fnal.gov/monitor/d/000000168/user-overview?var-cluster=fifebatch&var-user=davidc)

[kibana](https://fifemon.fnal.gov/monitor/d/000000168/user-overview?var-cluster=fifebatch&var-user=davidc)