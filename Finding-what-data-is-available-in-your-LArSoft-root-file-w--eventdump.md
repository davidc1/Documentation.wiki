If you want to identify what is available in a given LArSoft formated artROOT file you can use the eventdump module, which is available with any uboonecode version.

Using the eventdump may be useful if you want to make sure your input file contains the LArSoft data-products which you are trying to copy into LArLite format. Furhtermore, via the eventdump you can find the producer name of each data-product you are interested in. The example below shows how to use this command:

    lar -c eventdump.fcl -s /path/to/input.root

The output will show up as a large table in which data-products are listed. The following example line:

    DataRecoStage1and2 | caldata......................... | ..................... | std::vector<recob::Wire>............................... | 6180

Tells us that this file contains the data-product recob::Wire (which corresponds to the ``wire`` LArLite product) and was produced by the ``caldata`` module (``caldata`` is referred to as the producer name). This specific event contains 6180 recob::Wire objects.