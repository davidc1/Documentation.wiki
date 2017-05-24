To install various python packages which you may use on your own computer on the gpvms you can follow these instructions which were provided to me by [Wes](https://github.com/wesketchum):

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    setup uboonecode v06_26_01_03 -qe10:prof

    export PYTHONUSERBASE=/uboone/app/users/$USER/python_install
    mkdir -p $PYTHONUSERBASE
    cd $PYTHONUSERBASE
    cp /uboone/app/users/wketchum/python_install/get-pip.py $PYTHONUSERBASE
    python get-pip.py --prefix=$PYTHONUSERBASE

You can now install packages with the command used for the examples below:

    bin/pip install --user numpy
    bin/pip install --user matplotlib
    bin/pip install --user pandas
    bin/pip install --user root_numpy
    bin/pip install --user scipy

Finally, to use these packages, any time you log on to the gpvms:

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    setup uboonecode v06_26_01_03 -qe10:prof
    export PYTHONPATH=/uboone/app/users/$USER/python_install/lib/python2.7/site-packages:$PYTHONPATH

Test whether the packages are available to you by entering python interactively (`python` on the terminal) and importing the packages.