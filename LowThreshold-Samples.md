5E19 Reco1 input:

```
samweb create-definition LowThreshold5E19 " defname: prod_bnb_optfilter_mcc9.0_reco1_C1 and isparentof: (defname: data_bnb_mcc9.1_v08_00_00_25_reco2_C1_beam_good_reco2_5e19)"
```

```
-bash-4.2$ samweb create-definition davidc_5E19_optfilter_lowthreshold "defname: prod_bnb_swizzle_optfilter_inclusive_v3_C1 and run_number 5121, 5122, 5124, 5125, 5127, 5128 , 5130, 5643, 5134, 5647, 5136, 5720, 5138, 5653, 5142, 5655, 5656, 5146, 5147, 5151, 5153, 5154, 5155, 5157, 5160, 5161, 5162, 5164, 5167, 5168, 5169 , 5170, 5171, 5684, 5726, 5385, 5176, 5177, 5179, 5181, 5694, 5695, 5184, 5185, 5187, 5189, 5191, 5192, 5705, 5194, 5195, 5708, 5197, 5710, 5712, 5713 , 5203, 5204, 5718, 5719, 5208, 5722, 5211, 5724, 5725, 5214, 5215, 5216, 5729, 5730, 5731, 5733, 5393, 5226, 5229, 5565, 5233, 5235, 5748, 5237, 5239 , 5755, 5756, 5758, 5397, 5761, 5762, 5511, 5654, 5766, 5767, 5769, 5771, 5772, 5262, 5263, 5776, 5777, 5266, 5779, 5781, 5270, 5783, 5272, 5273, 5597 , 5275, 5277, 5278, 5280, 5281, 5804, 5805, 5806, 5808, 5809, 5810, 5583, 5819, 5820, 5821, 5822, 5823, 5824, 5825, 5826, 5315, 5829, 5830, 5831, 5832 , 5411, 5322, 5326, 5839, 5328, 5329, 5650, 5331, 5332, 5333, 5334, 5847, 5849, 5338, 5851, 5340, 5343, 5344, 5463, 5860, 5864, 5353, 5354, 5870, 5360 , 5361, 5362, 5363, 5364, 5365, 5366, 5367, 5368, 5881, 5370, 5371, 5885, 5374, 5375, 5376, 5377, 5891, 5892, 5382, 5895, 5384, 5897, 5703, 5899, 5390 , 5391, 5392, 5905, 5394, 5909, 5910, 5399, 5912, 5401, 5914, 5403, 5916, 5850, 5918, 5765, 5408, 5409, 5339, 5412, 5925, 5425, 5929, 5418, 5419, 5932 , 5933, 5935, 5424, 5937, 5938, 5427, 5940, 5941, 5942, 5924, 5432, 5428, 5946, 5436, 5437, 5440, 5442, 5515, 5444, 5430, 5450, 5451, 5452, 5517, 5923 , 5459, 5774, 5462, 5433, 5464, 5470, 5474, 5691, 5478, 5480, 5906, 5482, 5485, 5509, 5693, 5489, 5490, 5921, 5493, 5495, 5497, 5498, 5499, 5500, 5501 , 5741, 5504, 5506, 5507, 5508, 5782, 5697, 5512, 5513, 5271, 5516, 5904, 5518, 5519, 5520, 5521, 5522, 5523, 5525, 5526, 5527, 5528, 5531, 5532, 5533 , 5445, 5536, 5539, 5540, 5541, 5930, 5896, 5845, 5487, 5557, 5558, 5561, 5564, 5706, 5566, 5877, 5569, 5878, 5879, 5581, 5709, 5880, 5586, 5588, 5589 , 5778, 5593, 5567, 5598, 5601, 5606, 5607, 5608, 5609, 5614, 5617, 5827, 5886"
Dataset definition 'davidc_5E19_optfilter_lowthreshold' has been created with id 78941187
-bash-4.2$ samweb list-definition-files --summary davidc_5E19_optfilter_lowthreshold
File count:	14014
Total size:	9459410273606
Event count:	199245
```

Run1 C EXT input (from https://microboone-exp.fnal.gov/at_work/AnalysisTools/data/ub_datasets_reco1.html):
```
prod_extbnb_optfilter_mcc9.0_reco1_C1
prod_extbnb_optfilter_mcc9.0_reco1_C2
```
Run1 C EXT nslice filtered events:
```
prod_extbnb_swizzle_optfilter_inclusive_v3_C2_nslice_0109_v00
prod_extbnb_swizzle_optfilter_inclusive_v3_C1_nslice_0109_v00
```
Run1 C EXT Reco1:
```
prod_extbnb_swizzle_optfilter_inclusive_v3_C1_nslice_0109_v00_reco1_0117_v00
prod_extbnb_swizzle_optfilter_inclusive_v3_C2_nslice_0109_v00_reco1_0117_v00
```

Event filter:

```
larevt/v08_01_00_05d/source/larevt/Filters/EventFilter_module.cc

larevt/v08_01_00_05d/job/filters.fcl
```

SAM definitions:

5E19 BNB:

SliceID: `davidc_5E19_optfilter_lowthreshold_nslice_1228_v01`

Reco1: `davidc_5E19_optfilter_lowthreshold_nslice_1228_v01_reco1_1228_v05`

Reco2: `davidc_lowthreshold_5E19`

EXT C1:

Reco1: `prod_extbnb_swizzle_optfilter_inclusive_v3_C1_nslice_0109_v00_reco1_0117_v00`

Reco2: (647/653) `davidc_lowthreshold_EXTC1`

EXT C2:

Reco1: `prod_extbnb_swizzle_optfilter_inclusive_v3_C2_nslice_0109_v00_reco1_0117_v00`

Reco2: (641/661) `davidc_lowthreshold_EXTC2`

OVERLAY:

Reco2: `davidc_lowthreshold_OVERLAY`