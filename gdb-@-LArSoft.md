
    setup gdb
    gdb --args lar -c driver.fcl -s file.root
    [gdb]> catch throw
    [gdb]> run
    ... Program fails...
    [gdb]> where
    ... in analize() at myModule.cc::XX
