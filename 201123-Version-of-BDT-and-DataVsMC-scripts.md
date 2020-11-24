# BDT
## Hyperparameters: 
1. number of trees (ntrees): 400
2. tree depth: 2
3. learning rate (lr): 0.01
4. min child weight (mcw): 3 

## Cuts: 
1. FatJet_pt > 170 
2. FatJet_eta < 2.4
3. FatJet_btagDDBvL > 0.8
4. FatJet_btagDeepB < 0.4184
5. 90 < FatJet_msoftdrop < 200
6. 90 < FatJet_mass < 200

## Training Variables: 
1. FatJet_pt
2. FatJet_eta
3. FatJet_mass
4. FatJet_btagCSVV2
5. FatJet_btagDeepB
6. FatJet_msoftdrop
7. FatJet_btagDDBvL
8. FatJet_deepTagMD_H4qvsQCD 

## Weights
Only LHE weights are used 
1. ggH MC: 43920/999000
2. BGenFilter: 

|LHE_HT Range|Weight|
|----------|-------|
| 200-300 | 1 |
| 300-500 | 0.259 |
| 500-700 | 0.0515 | 
| 700-1000 | 0.01666 | 
| 1000-1500 | 0.00905 | 
| 1500-2000 |  0.003594 | 
| 2000-Inf | 0.001401 | 

3. bEnriched: 

|LHE_HT Range|Weight|
|----------|-------|
| 200-300 | 1 |
| 300-500 | 0.33 |
| 500-700 | 0.034 | 
| 700-1000 | 0.034 | 
| 1000-1500 | 0.024 | 
| 1500-2000 |  0.0024 | 
| 2000-Inf | 0.00044 | 



## MC used 
Signal MC: 
1. ggH_HPT (/cms/data/store/user/mcmaster/GGH_HPT.root) 
Background MC: 
1. bEnriched (/home/chosila/Projects/htoaa/QCD_bEnriched) 
2. BGenFilter (/home/chosila/Projects/htoaa/QCD_BGenFilter)



## Performance 
train set auc: 0.8492
test set auc: 0.8431
difference: 0.0061

## Workflow 
1. Variables from root files read into multiple pandas DataFrames
2. cuts applied 
3. max pt FatJet and corresponding variables are read into 1 compact dataframe 
4. weights and tag (1=signal/0=background) also added to dataframe
5. bEnriched dataframe cropped to match the size of the BGen dataframe (working on weighing the events instead) 
6. Data set split into 60% training, 40% testing (big testing set required for cross validation to use early stopping and prevent overtraining)
7. train (weights are applied here) 

# Data Vs MC
