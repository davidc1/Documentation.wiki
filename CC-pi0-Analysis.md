Production status on [MC](https://github.com/davidc1/Documentation/wiki/Selection2-filter-on-2.2-M-MC-events).

Production status on [DATA](https://github.com/davidc1/Documentation/wiki/Selection2-filter-on-Run1)

CC "selection2" filter:

    /uboone/app/users/davidc/v06_26_01_11/grid/grid_herb.xml
    /pnfs/uboone/scratch/users/davidc/v06_26_01_11/ccpi0_herb/0301/prod_reco_optfilter_bnb_v11_unblind_mcc8b1/

Pixel tagging:

    /uboone/app/users/davidc/v06_26_01_11/grid/grid_supera.xml
    /pnfs/uboone/scratch/users/davidc/v06_26_01_11/ccpi0_supera/0301/prod_reco_optfilter_bnb_v11_unblind_mcc8b1/

Supera output @ Wu:

    /data/dcaratelli/sel2ccpi0_0301/

SSNet output @ gpvm:

    /uboone/data/users/davidc/sel2ccpi0_0301

SSNet -> LArSoft:

    /pnfs/uboone/scratch/users/davidc/v06_26_01_10/ssnet_herb/0301/prod_reco_optfilter_bnb_v11_unblind_mcc8b1/
    /uboone/app/users/davidc/v06_26_01_10/grid/ccpi0/grid_ssnet_herb.xml

Proximity & ShowerReco:

    /uboone/app/users/davidc/v06_67_01/grid/grid_proximity_herb.xml
    /pnfs/uboone/scratch/users/davidc/v06_67_01/proximity_herb/0301/prod_reco_optfilter_bnb_v11_unblind_mcc8b1/
    /uboone/app/users/davidc/v06_67_01/grid/grid_showerreco_herb.xml
    /pnfs/uboone/scratch/users/davidc/v06_67_01/showerreco_herb/0307/prod_reco_optfilter_bnb_v11_unblind_mcc8b1/

Pi0 filter (57/3060 pass):

    /uboone/data/users/davidc/sel2ccpi0_0301/outputshowers.root

Hand-Scan filters:

v06_67_01 [running on sel2 output]

    /uboone/data/users/davidc/sel2ccpi0_0301/pi0eventfilter.root

v06_26_01_10 [running on 5E19]

    /uboone/app/users/davidc/gammacatcher/grid/grid_pi0eventfilter_herb.xml
    /pnfs/uboone/scratch/users/davidc/v06_26_01_10/pi0eventfilter/0308/prod_reco_optfilter_bnb_v11_unblind_mcc8b1/

SAMPLES:
(see page here: [JZ samples](https://docs.google.com/spreadsheets/d/1bjVFToPnG4vSJee2Uv_bgkHSiHXRrYfMi9tvw8JQ1AM/edit#gid=1616018725))

MC high-stats: zennamo_v1_CCpizeroHighStats_detsyst_cv
DATA 5E19 unblinded: prod_reco_optfilter_bnb_v11_unblind_mcc8

OVERLAY:

    ecohen_physical_files_adi_prodgenie_bnb_nu_uboone_overlay_cosmic_data_100K_reco2
    /uboone/app/users/davidc/v06_26_01_11/grid/grid_truthfilter.xml
    /uboone/app/users/davidc/v06_26_01_11/grid/overlay.txt
    /pnfs/uboone/scratch/users/davidc/v06_26_01_11/ccpi0_supera/0312/overlay/ -> SSNet
    /pnfs/uboone/scratch/users/davidc/v06_26_01_10/ssnet_herb/0312/overlay/ -> SSNet in LArSoft
    /pnfs/uboone/scratch/users/davidc/v06_67_01/showerreco_herb/0312/overlay/*/showerreco_full.root -> Full reco output

Reconstruction being incorporated into LArSoft currently under uboonecode/[BasicShowerReco](https://github.com/davidc1/BasicShowerReco) in v 06_50_00.

SSNet -> LArSoft hit creation incorporated into uboonecode repository's DL_br branch with [this commit](https://cdcvs.fnal.gov/redmine/projects/uboonecode/repository/revisions/72fbbf9458f0b70c9c643d80c62f0dc3d8e3abbd).
Instructions for running SSNet pixel tagging available [here](https://github.com/davidc1/Documentation/wiki/SSNet-@-Wu).

Currently storing output of "Selection 2" ([DocDB 12671](https://microboone-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=12671)) at:

    /pnfs/uboone/scratch/users/davidc/ccpi0
    /pnfs/uboone/scratch/users/davidc/ccpi0_ssnet

Save CC interaction vertex [MODULE NAME] @

    /pnfs/uboone/scratch/users/davidc/ccvertex/

Photon cluster making from SSNet hits:

    /uboone/app/users/davidc/gammacatcher/srcs/uboonecode/uboone/GammaCatcher/run_ssnetclustering.fcl

Output @

    /pnfs/uboone/scratch/users/davidc/ssnetclustering/

Test files @

    /uboone/data/users/davidc/CCvtx.root
    /uboone/data/users/davidc/CCvtx_proximity.root


@ CosmicFilter_module.cc

Additional cosmic-removal after SSNet:
take all pandoraCosmic tracks which pass within ROI of vertex, but not associated to vertex. Apply quality cut on length to make sure they are muons. Remove all hits associated to these tracks, as well as all hits from delta-ray PFParticles associated. Output stored @

    /pnfs/uboone/scratch/users/davidc/ssnetclustering_cosmicremoval/

Example @

    /uboone/data/users/davidc/CCvtx_proximity_cosmicremoval.root

Running merging/matching/3dreco. Example output:

    /uboone/app/users/davidc/v06_67_01/srcs/uboonecode/uboone/BasicShowerReco/ClusterMerging/mergematch.root



DEBUG:

    /pnfs/uboone/scratch/users/davidc/v06_67_01/proximity_herb/0312/overlay/5008382_32/showerreco.root

* run 6866, ev 1553. 
    * Matching fails on drift-direction shower.
    * shower start point seems offset in U/V planes.



