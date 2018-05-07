Unbiased definitions for Run3:

    prod_numiunbiased_swizzle_inclusive_v5
    prod_bnbunbiased_swizzle_inclusive_v5
    prod_extunbiased_swizzle_inclusive_v5

These definitions cover a wide-range of times. To focus on more recent data-taking, we should only consider data taken between Feb 1st (run 14866) and May 2nd (run 16400)

Equivalent definitions, with these run-ranges, can be found below:

    davidc_prod_numiunbiased_swizzle_inclusive_v5_runrange_14866_16400
    davidc_prod_bnbunbiased_swizzle_inclusive_v5_runrange_14866_16400
    davidc_prod_extunbiased_swizzle_inclusive_v5_runrange_14866_16400

Before using these definitions, you must pre-stage them with the command:

    samweb prestage-dataset --defname="DEFNAME"

And, in general, please follow the best-practices on [DocDB 14184](https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=14184&filename=uboone_grid_feb27_2018.pdf&version=2) for job submission.

To setup and run the code:

     source /grid/fermiapp/products/uboone/setup_uboone.sh
     setup uboonecode v06_26_01_13 -q e10:debug

The fhicl file to be used can be found at the path 

    /uboone/app/users/davidc/numiSWt/swtrigger.fcl

The main section of code of relevance in this fhicl file is the last line:

    physics.filters.swtrigger.NUMI_FEMBeamTriggerAlgo.TriggerThresPHMAX: 50

Which indicates the threshold to apply to the NuMI trigger condition, in ADCs. This is the value which should be scanned, in order to reproduce a plot such as 

![swtrigger](http://www.nevis.columbia.edu/~dcaratelli/showandtell/SW_BNB_NUMI.png)
