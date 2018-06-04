Samples available here:

    /uboone/data/users/davidc/SUMMER18/dEdx

TTree format:

In the "shrreclustercosmic" TFolder you can find the "_dedx_tree" TTree.

    root [4] _dedx_tree->Show(0)
    ======> EVENT:0
     px              = -0.832983
     py              = -0.515709
     pz              = 0.20046
     pl0             = 1919378787
     pitch0          = 0.5486
     ntot0           = 47
     nhits0          = 6
     dedx0           = 1.63737
     _dedx0_v        = (vector<double>*)0x22fa920
     _dist0_v        = (vector<double>*)0x2316780
     pl1             = 1865311337
     pitch1          = 1.93524e+261
     ntot1           = 1697460785
     nhits1          = 1768043574
     dedx1           = 1.72627e+243
     _dedx1_v        = (vector<double>*)0x2300b70
     _dist1_v        = (vector<double>*)0x2372ea0
     pl2             = 1882154866
     pitch2          = 1.49656
     ntot2           = 35
     nhits2          = 1
     dedx2           = 1.45233
     _dedx2_v        = (vector<double>*)0x23180b0
     _dist2_v        = (vector<double>*)0x22afbe0

The _dedx2_v shows the measured dE/dx along each segment for each reconstructed shower. 

![dedxall](http://www.nevis.columbia.edu/~dcaratelli/showandtell/dedxall.png)

The dependence of the reconstructed dE/dx on track angle will also be interesting to study. Should we account for this in the likelihood? See some slides on this in [DocDB 15552](https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=15552&filename=ShrReco_RecoLunch_05162018.pdf&version=2).

![dedxangle](http://www.nevis.columbia.edu/~dcaratelli/showandtell/dEdxangle.png)