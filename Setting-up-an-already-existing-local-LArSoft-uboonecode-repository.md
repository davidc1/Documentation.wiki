If you have already checked out and built uboonecode and simply need to set it up in order to run larsoft commands you can follow these instructions.

What if you haven't checked out the uboonecode repository and built it a first time? Instructions are here:

How to: [setup uboonecode so that you can translate files into larlite format](https://github.com/davidc1/Documentation/wiki/uboonecode---larlite-setup).

How to: [setup uboonecode and specifically building the SNStreamSim modules](https://github.com/davidc1/Documentation/wiki/Running-Supernova-Compression-emulation-in-LArSoft).

Assumptions on version numbers and paths, which you should edit to fit your needs:

your local uboonecode repository lives at /uboone/app/users/$USER/vXX_XX_XX
The uboonecode version you are using is vXX_XX_XX -q eY:prof

Once you have logged on to the gpvm machines:

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    setup uboonecode vXX_XX_XX -q eY:prof
    cd /uboone/app/users/$USER/vXX_XX_XX
    source localProducts_larsoft_vXX_XX_XX_eY_prof/setup
    mrbsetenv
    
Now, you may be developing code within the repository. As long as you are simply editing fhicl files and larsoft modules which already exist, you can implement your changes by building the code with make install:

    cd $MRB_BUILDDIR
    mrbsetenv
    make install
    mrbslp

Hint: if you make changes to a single folder within uboonecode, such as uboonecode/uboone/SNStreaSim/ you can speed up the process by building only within the SNStreamSim repository:

    mrbsetenv
    cd $MRB_BUILDDIR/uboonecode/uboone/SNStreamSim/
    make install

If you create a new fhicl file, you do not need to build again, as long as you specify the full path to the fhicl file you are using to run your larsoft command [`lar -c fhicl.fcl -s FILE`].