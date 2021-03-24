Hi David - sure, if you're up for running the detector variations yourself I don't see a problem with that. The only issue would be if there is a very large number of events to process, in which case things might go more quickly with access to the production team's priority job scheduling.

Running the different detector variations is indeed just a matter of updating the fcl files. I'd suggest using the same uboonecode release for all variations though. Generally we use the latest MCC9.0 release for reco1 and the latest MCC9.1 release for reco2 (see https://cdcvs.fnal.gov/redmine/projects/uboone-physics-analysis/wiki/MCC9_Release_Page).

Regarding workflows...
The SCE and Recomb2 variations use the same reco2 workflow as the CV sample. These variations are applied in the reco1 stage, immediately after wirecell_g4_uboone.fcl . For SCE, insert wirecell_reg4_SCE_DataDrivenVar.fcl in between wirecell_g4_uboone.fcl and wirecell_detsim_overlay_uboone.fcl. For the Recomb2 variation, insert wirecell_reg4_recombination_2.fcl at this same location. For production, we generally run up to and including wirecell_g4_uboone.fcl in a first round of processing, and use the output of that dedicated gen/g4 stage as the common input to the CV, SCE, and Recomb2 reco1 stages.

The wiremod and light yield variations are applied in the reco2 stage using CV reco1 inputs.

Wiremod Reco2 Workflows:

Run1:
```
  <fcl> WIREMOD VARIATION FCL (SEE BELOW) </fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_wiremod_stage1b.fcl</fcl>
  <fcl>standard_larcv_uboone_mctruth_prod.fcl</fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_wiremod_stage1c.fcl</fcl>
  <fcl>wirecell_detsim_optical_overlay_uboone.fcl</fcl>
  <fcl>standard_overlay_optical_uboone.fcl</fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_optical.fcl</fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_stage2.fcl</fcl>
  <fcl>reco_uboone_data_mcc9_1_8_driver_poststage2_filters_Overlay.fcl</fcl>
  <fcl>standard_larcv_uboone_mc2d_optical_prod.fcl</fcl>
  <fcl>standard_larcv_uboone_mc2d_prod.fcl</fcl>
```

Run 3a:

```
  <fcl>crt_merge_extra_v06_26_01_26.fcl</fcl>
  <fcl> WIREMOD VARIATION FCL (SEE BELOW) </fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_wiremod_stage1b.fcl</fcl>
  <fcl>standard_larcv_uboone_mctruth_prod.fcl</fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_wiremod_stage1c.fcl</fcl>
  <fcl>wirecell_detsim_optical_overlay_uboone.fcl</fcl>
  <fcl>standard_overlay_notpc_uboone.fcl</fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_optical.fcl</fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_stage2.fcl</fcl>
  <fcl>reco_uboone_data_mcc9_1_8_driver_poststage2_filters_Overlay.fcl</fcl>
  <fcl>standard_larcv_uboone_mc2d_optical_prod.fcl</fcl>
  <fcl>standard_larcv_uboone_mc2d_prod.fcl</fcl>
```

Run 3b:

```
  <fcl>crt_merge_extra_v06_26_01_13.fcl</fcl>
  <fcl> WIREMOD VARIATION FCL (SEE BELOW) </fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_wiremod_stage1b.fcl</fcl>
  <fcl>standard_larcv_uboone_mctruth_prod.fcl</fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_wiremod_stage1c.fcl</fcl>
  <fcl>wirecell_detsim_optical_overlay_uboone.fcl</fcl>
  <fcl>standard_overlay_notpc_uboone.fcl</fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_optical.fcl</fcl>
  <fcl>reco_uboone_mcc9_8_driver_overlay_stage2.fcl</fcl>
  <fcl>reco_uboone_data_mcc9_1_8_driver_poststage2_filters_Overlay.fcl</fcl>
  <fcl>standard_larcv_uboone_mc2d_optical_prod.fcl</fcl>
  <fcl>standard_larcv_uboone_mc2d_prod.fcl</fcl>
```

The wiremod variation fcl you should substitute in at the indicated spot in the above workflows is:

```
WireModX: reco_uboone_mcc9_8_driver_overlay_wiremod_ScaleX_stage1a.fcl
WireModYZ: reco_uboone_mcc9_8_driver_overlay_wiremod_ScaleYZ_stage1a.fcl
WireModThetaXZ: reco_uboone_mcc9_8_driver_overlay_wiremod_ScaleAngleXZ_stage1a.fcl
WireModThetaYZ: reco_uboone_mcc9_8_driver_overlay_wiremod_ScaleAngleYZ_stage1a.fcl
WireModdEdX: reco_uboone_mcc9_8_driver_overlay_wiremod_ScaledEdX_stage1a.fcl
```

Light Yield Variation Workflows:

Run 1:

```
<fcl> Light Yield Variation FCL (see below) </fcl>
<fcl>wirecell_detsim_optical_overlay_uboone.fcl</fcl>
<fcl>standard_overlay_optical_uboone.fcl</fcl>
<fcl>reco_uboone_mcc9_8_driver_overlay_optical.fcl</fcl>
<fcl>reco_uboone_mcc9_8_driver_overlay_stage2.fcl</fcl>
<fcl>reco_uboone_data_mcc9_1_8_driver_poststage2_filters_Overlay.fcl</fcl>
<fcl>standard_larcv_uboone_mc2d_optical_prod.fcl</fcl>
<fcl>standard_larcv_uboone_mc2d_prod.fcl</fcl>
```

Run 3a:

```
<fcl>crt_merge_extra_v06_26_01_26.fcl</fcl>
<fcl> Light Yield Variation FCL (see below) </fcl>
<fcl>wirecell_detsim_optical_overlay_uboone.fcl</fcl>
<fcl>standard_overlay_notpc_uboone.fcl</fcl>
<fcl>reco_uboone_mcc9_8_driver_overlay_optical.fcl</fcl>
<fcl>reco_uboone_mcc9_8_driver_overlay_stage2.fcl</fcl>
<fcl>reco_uboone_data_mcc9_1_8_driver_poststage2_filters_Overlay.fcl</fcl>
<fcl>standard_larcv_uboone_mc2d_optical_prod.fcl</fcl>
<fcl>standard_larcv_uboone_mc2d_prod.fcl</fcl>
```

Run3b:

```
<fcl>crt_merge_extra_v06_26_01_13.fcl</fcl>
<fcl> Light Yield Variation FCL (see below) </fcl>
<fcl>wirecell_detsim_optical_overlay_uboone.fcl</fcl>
<fcl>standard_overlay_notpc_uboone.fcl</fcl>
<fcl>reco_uboone_mcc9_8_driver_overlay_optical.fcl</fcl>
<fcl>reco_uboone_mcc9_8_driver_overlay_stage2.fcl</fcl>
<fcl>reco_uboone_data_mcc9_1_8_driver_poststage2_filters_Overlay.fcl</fcl>
<fcl>standard_larcv_uboone_mc2d_optical_prod.fcl</fcl>
<fcl>standard_larcv_uboone_mc2d_prod.fcl</fcl>
```

The light yield variation fcl you should substitute in at the indicated spot in the above workflows is:

```
LY Down: wirecell_reg4_LY_suppression75.fcl
LY Rayleigh:  wirecell_reg4_LY_reyliegh.fcl
LY Attenuation:  wirecell_reg4_LY_suppression75attenuation8m.fcl
```

Let me know if you have any questions - I'd be happy to clarify if anything is unclear!