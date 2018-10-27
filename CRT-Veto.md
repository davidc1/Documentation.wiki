h3. Status of CRT veto in LArSoft:

The CRT veto module is currently in the [feature/crb_cosmic_crt_hit_filter](https://cdcvs.fnal.gov/redmine/projects/ubcrt/repository?utf8=%E2%9C%93&rev=feature%2Fcrb_cosmic_crt_hit_filter) branch of ubcrt.

h3. CRT veto OpReco / TPC dropping module:

    /uboone/data/users/davidc/CRTveto/run_opreco.fcl 
    /uboone/data/users/davidc/CRTveto/run_opreco_notpc.fcl  -> runs on NOTPC data, selects BNb and EXTBNB, and runs 
PMT optical precuts

Output of jobs can be found from xml: /uboone/app/users/davidc/v06_26_01_16/grid_crtveto.xml

h3. CRT 1-week no-TPC data:

    davidc_prod_notpc_swizzle_crt_inclusive_v6_15340_15432

After processing:

    off-beam NuMI (w/ precuts): /pnfs/uboone/persistent/users/davidc/CRTveto/davidc_prod_notpc_swizzle_crt_inclusive_v6_15340_15432/offbeamnumi_dlprecuts.txt
    on-beam NuMI (w/ precuts): /pnfs/uboone/persistent/users/davidc/CRTveto/davidc_prod_notpc_swizzle_crt_inclusive_v6_15340_15432/onbeamnumi_dlprecuts.txt
    off-beam NuMI (no precuts): /pnfs/uboone/persistent/users/davidc/CRTveto/davidc_prod_notpc_swizzle_crt_inclusive_v6_15340_15432/offbeamnumi.txt
    on-beam NuMI (no precuts): /pnfs/uboone/persistent/users/davidc/CRTveto/davidc_prod_notpc_swizzle_crt_inclusive_v6_15340_15432/onbeamnumi.txt
    on-beam BNB: /pnfs/uboone/persistent/users/davidc/CRTveto/davidc_prod_notpc_swizzle_crt_inclusive_v6_15340_15432/offbeambnb.txt
    off-beam BNB: /pnfs/uboone/persistent/users/davidc/CRTveto/davidc_prod_notpc_swizzle_crt_inclusive_v6_15340_15432/onbeambnb.txt

h3. Results:

    BNB ON [42025 events]
    TOP only: 8616/31375 (27.5%) vetoed
    ALL : 16455/31375 (52.4%) vetoed
    BNB OFF [48104 events]
    TOP only: 12159/33079 (36.8%) vetoed
    ALL : 21442/33079 (64.8%) vetoed

CRT documentation [from Michelle]:

Status of CRT reconstruction:
Merged files have CRT hits added to the raw files for a -2,+4 ms window around the event trigger.  A hit is formed when there is a time coincidence between two or more perpendicular strips in the same CRT module.
A feature branch off of v06_26_01_16 (feature/mstancar_crt_tracking) has the latest code for making CRT tzeros and CRT tracks. 
There are a series of presentations and an internal note in the docdb for documentation, almost all have David Lorca’s name associated to them as one of the authors.  Docdb 14811 in particular has details of the timing definitions and how to compare CRT times to that of the TPC and PMTs.

To produce TTrees that read in PMT and CRT hit information for veto:

    setup uboonecode v06_26_01_16 -q e10:prof
    cd /uboone/app/users/davidc/v06_26_01_16/
    source localProducts_larsoft_v06_26_01_12_e10_prof/setup
    mrbsetenv
    mrbslp

To produce TTrees:

    /uboone/data/users/davidc/CRTveto/TrackDump_Cosmic.fcl # to run matching using Cosmic flashes [for eff. measurement]
    /uboone/data/users/davidc/CRTveto/TrackDump_Beam.fcl # to use the veto

Current analysis with output of TTrees:

[https://github.com/davidc1/Documentation/blob/master/CRTveto.ipynb](https://github.com/davidc1/Documentation/blob/master/CRTveto.ipynb)



NuMI datasets:

    davidc_prod_extnumi_swizzle_crt_inclusive_v6_run_15260_15400
    davidc_prod_numi_swizzle_crt_inclusive_v6_run_15260_15400

Processing:

    /uboone/app/users/davidc/jobs/CRTVeto/data_numi_run1_reco1reco2_v4.xml
    /uboone/data/users/davidc/CRTVeto/

Notebook / Data:

    /home/david/Neutrinos/CRTveto/
    /home/david/data/CRTveto/

On-to-Off beam contributions from SWT:

    davidc_prod_numiunbiased_swizzle_crt_inclusive_v6_run_15260_15400 [7k events]
    davidc_prod_extunbiased_swizzle_crt_inclusive_v6_run_15260_15400  [100k events]
   