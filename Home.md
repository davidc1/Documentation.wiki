# Setting up LArSoft's uboonecode repository w/ the LArLite data-scanner

You will need access to the uboonegpvm machines in order to follow these instructions. If you are setting up the repository for the first time, you should log on to uboonebuild01.fnal.gov in order to build your code faster. For daily use you should use uboonegpvm0X.fnal.gov [x = 1,..,7].

Start following the instructions below to setup / build your code:

    source /grid/fermiapp/products/uboone/setup_uboone.sh

Then, setup the uboonecode repository version you are interested in. To find the available tags, type:

   ups list -aK+ uboonecode

In this tutorial we will use v06_26_02

   setup uboonecode v06_26_02 -q e10:prof

Next, create a new directory in your /app/ area where you want your local repository to live and start setting up the repository:

    cd /uboone/app/users/$USER
    mkdir v06_26_02
    cd v06_26_02
    mrb  newDev
    source localProducts_larsoft_v06_26_02_e10_prof/setup
    
Now we will check out the uboonecode repository. This may take a while:

    cd $MRB_SRCS/
