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
    
On-beam  pass stats: 502 on 5222 -> 9.61% +/- 0.41%

Off-beam pass stats: 442 on 5000 -> 8.21% +/- 0.19%

Therefore beam contribution on on-beam sample is 14.5%

pass rate for On-beam: 24.4%

pass rate for Off-beam: 20.7%

On = Off + Beam

On = 1.145 Off

After CRT cuts

0.244 * On = 0.207 * Off + A * 0.145 * Off

A = 0.50

S:B before = 1:6.90

S:B after  = 1:2.86

Assuming the 50% killed is all not interesting (either because we assume it is dirt + cryo, or because we are doing a contained analysis):

S:B before = 1:14.8

S:B after  = 1:3.06
