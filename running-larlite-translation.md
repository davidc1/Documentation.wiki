Once you have successfully set-up your uboonecode repository following the instructions at [this link](https://github.com/davidc1/Documentation/wiki/uboonecode---larlite-setup) you can start running LArSoft -> LArLite translation modules.

Running the larsoft-larlite translation requires an input artROOT file which contains data or MC in a larsoft-compatible format, as well as a fhicl file used to run the LArSoft module responsible for doing the translation.

You can find fhicl files relevant for performing the translation at the path:

    $MRB_SOURCE/uboonecode/uboone/LiteMaker/job/

An example fhicl file can be found at the path below. I will refer to this as the "main" fhicl file.

    $MRB_SOURCE/uboonecode/uboone/LiteMaker/job/litedata/larlite_maker_datamin.fcl

With the fhicl and input artROOT file, you are now ready to run the module:

    lar -c larlite_maker_datamin.fcl -s /path/to/input.root

This will produce several output .root files. These can be used as input to your LArLite analysis.

You will likely want to write your own fhicl file that copies only the information you are interested in. Doing so requires a certain familiarity with the larlite [data-products](https://github.com/larlight/larlite/tree/trunk/core/DataFormat). You can select which data-products to translate by editing the ``analyzers`` block of code. In here, you can add all modules required. To find which modules you should use, and how they are labeled, you can explore the "litedatamin_" and "litemc_" fhicl files. For example, if you open the "litedatamin_wire.fcl" files you will see that the first line reads:

    litedatamin_wire: @local::litemaker_base

The name of this module, litedatamin_wire, is included in the main fhicl file in the ``analyzers`` block:

    wire:          @local::litedatamin_wire

The ``wire`` module is then added to the list of modules to be run in the ``analyzeIt`` block of code.

In order to write your own main fhicl files, you can go through the various fcl files available, explore them to find which modules are run by each, then add each desired module to the list in the main fhicl file.