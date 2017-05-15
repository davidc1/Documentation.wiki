Once you have successfully set-up your uboonecode repository following the instructions at [this link](https://github.com/davidc1/Documentation/wiki/uboonecode---larlite-setup) you can start running LArSoft -> LArLite translation modules.

Running the larsoft-larlite translation requires an input artROOT file which contains data or MC in a larsoft-compatible format, as well as a fhicl file used to run the LArSoft module responsible for doing the translation.

You can find fhicl files relevant for performing the translation at the path:

    $MRB_SRCS/uboonecode/uboone/LiteMaker/job/

An example fhicl file can be found at the path:

    $MRB_SRCS/uboonecode/uboone/LiteMaker/job/litedata/larlite_maker_datamin.fcl

You will likely want to write your own fhicl file that copies only the information you are interested in.
