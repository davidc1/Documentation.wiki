CRT documentation [from Michelle]:

    To produce TTrees that read in PMT and CRT hit information for veto:


    setup uboonecode v06_26_01_16 -q e10:prof
    cd /uboone/app/users/davidc/v06_26_01_16/
    source localProducts_larsoft_v06_26_01_12_e10_prof/setup
    mrbsetenv
    mrbslp

To produce TTrees:

    /uboone/data/users/davidc/CRTveto/TrackDump_Cosmic.fcl # to run matching using Cosmic flashes [for eff. measurement]
    /uboone/data/users/davidc/CRTveto/TrackDump_Beam.fcl # to use the veto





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
   