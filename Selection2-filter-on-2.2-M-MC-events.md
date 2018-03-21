input definition:

    prodgenie_bnb_nu_cosmic_uboone_mcc8.7_reco2

split into:

    samweb create-definition davidc_prodgenie_bnb_nu_cosmic_uboone_mcc8.7_reco2_00 "defname: prodgenie_bnb_nu_cosmic_uboone_mcc8.7_reco2 with limit 11000"
    samweb create-definition davidc_prodgenie_bnb_nu_cosmic_uboone_mcc8.7_reco2_01 "defname: prodgenie_bnb_nu_cosmic_uboone_mcc8.7_reco2 with limit 11000 offset 11000" 
    samweb create-definition davidc_prodgenie_bnb_nu_cosmic_uboone_mcc8.7_reco2_02 "defname: prodgenie_bnb_nu_cosmic_uboone_mcc8.7_reco2 with limit 11000 offset 22000"
    samweb create-definition davidc_prodgenie_bnb_nu_cosmic_uboone_mcc8.7_reco2_03 "defname: prodgenie_bnb_nu_cosmic_uboone_mcc8.7_reco2 with limit 11000 offset 33000"

For each definition:

    samweb prestage-dataset --defname=davidc_prodgenie_bnb_nu_cosmic_uboone_mcc8.7_reco2_00

xml @:

    /uboone/app/users/davidc/v06_26_01_12/grid/grid_sel2ccpi0_mc.xml