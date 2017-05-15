This tutorial provides a few basic commands which you can use to locate data/MC files for MicroBooNE. 

Where to find MC files: [AT MCC8 page](http://www-microboone.fnal.gov/at_work/AnalysisTools/mc/mcc8.0/details.html).
Where to find DATA: [Run 1 processing](http://www-microboone.fnal.gov/at_work/AnalysisTools/data/ub_datasets_v3.html).

More links to data location can be found on the [AT page](http://www-microboone.fnal.gov/at_work/AnalysisTools/) in the "Datasets" section.

From these pages you will be able to find SAM dataset definitions. These can be used, along with the SAM tools, to locate input data. Using samweb commands on the gpvm machines requires having samweb setup. If you have setup uboonecode samweb tools will be available.

Throughout this note I will use as an example SAM definition the one which locates data from Run1 taken with an unbiased trigger: ``prod_extunbiased_swizzle_open_inclusive_v3``.

Given a samweb definition you can find out some basic information about it with the following command:

    samweb list-definition-files --summary prod_extunbiased_swizzle_open_inclusive_v3

This command will list the number of files in the definition (File count) as well as the total number of events (Event count).

To list the actual files available, use the same command without the --summary option:

    samweb list-definition-files prod_extunbiased_swizzle_open_inclusive_v3

This will produce a list of all files in the definition. Given a file, to locate its exact path:

    samweb locate-file file_name.root

Likely these files are stored in the /pnfs/ area. If you want to copy one or more files to your more easily accessible /data/ folder you can use the ifdh command:

    ifdh cp /path/to/file_name.root /uboone/data/user/$USER/where_to_save.root

Be careful: each LArSoft formatted file is likely to be large (several GB) and you have a 1.5 TB disk-space limit in your /data/ folder. I try to only copy over one or a few files which I will use for debugging purposes.