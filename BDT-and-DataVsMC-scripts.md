
 **Table of Contents**

* [BDT](#BDT) 
  * [Hyperparameters](#Hyperparameters)
  * [Cuts](#Cuts)
  * [Training Variables](#Training-Variables)
  * [Weights](#Weights)
  * [Files used](#Files-used) 
  * [Performance](#Performance)
  * [Workflow](#Workflow)
* [Data Vs MC](#Data-Vs-MC)
  * [Cuts](#dataVsMC-Cuts)
  * [Variables plotted](#Variables-plotted)
  * [Weights](#dataVsMC-Weights)
  * [Files used](#dataVsMC-Files-used)
  * [Workflow](#dataVsMC-Workflow)
* [Neural Network](#Neural-Network)
  * [Replacements](#Replacements)
  * [Cuts](#Cuts)
  * [Weights](#Weights)


# BDT
## Hyperparameters:
[BDT Code](https://github.com/chosila/htoaa/blob/extraBg/htoaa_BDT3.py) 
1. number of trees (ntrees): 400
2. tree depth: 2
3. learning rate (lr): 0.01
4. min child weight (mcw): 3 

## Cuts: 
[Cuts Code ](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L275)
1. FatJet_pt > 170 
2. |FatJet_eta| < 2.4
3. FatJet_btagDDBvL > 0.8
4. FatJet_btagDeepB > 0.4184
5. 90 < FatJet_msoftdrop < 200
6. 90 < FatJet_mass < 200

## Training Variables: 
[Training variables code ](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L111)

Baseline 
1. FatJet_pt
2. FatJet_eta
3. FatJet_mass
4. FatJet_btagCSVV2
5. FatJet_btagDeepB
6. FatJet_msoftdrop
7. FatJet_btagDDBvL
8. FatJet_deepTagMD_H4qvsQCD 

High discriminatory
1. FatJet_n2b1
2. SubJet_mass(1)
3. SubJet_mass(2)
4. SubJet_tau1(1)
5. FatJet_nSV 

Medium discriminatory 
1. FatJet_n3b1
2. FatJet_tau2
3. SubJet_n2b1(1)
4. SubJet_pt(1)|FatJet_pt
5. SubJet_pt(2)|FatJet_pt
6. SubJet_btagDeepB(2)
7. SubJet_tau1(2)



## Weights

Only LHE weights are used. 
1. ggH MC:  

[GGH weight code](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L345)  
wgt = 3.9 - 0.4*log(FatJet_pt)/log(2)  
wgt < 0.1 --> 0.1



2. BGenFilter: 

[BGen weights code](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L349)## 

|LHE_HT Range|Weight|
|----------|-------|
| 200-300 | 1 |
| 300-500 | 0.259 |
| 500-700 | 0.0515 | 
| 700-1000 | 0.01666 | 
| 1000-1500 | 0.00905 | 
| 1500-2000 |  0.003594 | 
| 2000-Inf | 0.001401 | 

QCD Correction:  
wgt = 4.346 - 0.356*log(LHE_HT)/log(2). 
wgt < 0.1 --> 0.1

final_weights = LHE_weights*QCD_corrections, then scaled so sum = 21.56

3. bEnriched: 

[bEnr weights code](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L375)

|LHE_HT Range|Weight|
|----------|-------|
| 200-300 | 1 |
| 300-500 | 0.33 |
| 500-700 | 0.034 | 
| 700-1000 | 0.034 | 
| 1000-1500 | 0.024 | 
| 1500-2000 |  0.0024 | 
| 2000-Inf | 0.00044 | 

QCD correction:   
wgt = 4.346 - 0.356*log(LHE_HT)/log(2)  
wgt < 0.1 --> 0.1

final_weights = LHE_weights*QCD_corrections, then scaled so sum = 8.20

4. TTBar Jets: 
[TTbar weight code ](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L402)  
wgt = 831760.0 / 10244307

5. ZJets:  
[ZJets weight code](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L405)
  
|LHE_HT range|Weight|
|------------|------|
| 400-600 | 145400/16704355 |
| 600-800 | 34000/14642701 |
| > 800 | 18670/10561192 | 

6. WJets:  
[WJets weight code ](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L415)

|LHE_HT range|Weight|
|------------|------|
| 400-600 | 315600/10071273 |
| 600-800 | 68570/15298056 |
| > 800 | 34900/14627242 | 



## Files used 
Signal MC: 
1. ggH_HPT (`/cms/data/store/user/mcmaster/GGH_HPT.root`) 
Background MC: 
I do not remember where the files were copied from, as these are older than (ls /cms/data/store/user/abrinke1/NanoAOD/2018/MC/QCD/QCD_bEnriched/Nano25Oct2019/SkimsFatJet/*root | grep "HT" | grep "doubB_0p8") but I can retrain my BDT using the newer dataset. 
1. bEnriched QCD (`/home/chosila/Projects/htoaa/QCD_bEnriched`) 
2. BGenFilter QCD (`/home/chosila/Projects/htoaa/QCD_BGenFilter`)
3. WJets (/cms/data/store/user/abrinke1/NanoAOD/2018/MC/WJets/WJetsToQQ_qc19_3j_TuneCP5_13TeV-madgraphMLM-pythia8/Nano25Oct2019/SkimsFatJet/) (Jan 16, 20)
4. ZJets (/cms/data/store/user/abrinke1/NanoAOD/2018/MC/ZJets/ZJetsToQQ_qc19_4j_TuneCP5_13TeV-madgraphMLM-pythia8/Nano25Oct2019/SkimsFatJet/) (Jan 16, 20)
5. TTbar (/cms/data/store/user/abrinke1/NanoAOD/2018/MC/TTJets/TTJets_TuneCP5_13TeV-madgraphMLM-pythia8/Nano25Oct2019/SkimsFatJet/) (Jan 16, 20)

## Performance 
train set auc: 0.8492

test set auc: 0.8431

difference: 0.0061

## Workflow 
1. Variables from root files read into multiple pandas DataFrames
2. Cuts are applied to each variable. Events containing variables that do not pass the cuts are then cut out as well. 
3. Max pt FatJet and corresponding variables are read into 1 compact dataframe 
4. LHE_HT Weights and tag (1=signal/0=background) also added to dataframe
5. bEnriched dataframe cropped to match the size of the BGen dataframe (working on weighing the events instead) 
6. Data set split into 60% training, 40% testing (big testing set required for cross validation to use early stopping and prevent overtraining)
7. Train (weights are applied here) 

# Data Vs MC

## Cuts <a name="dataVsMC-Cuts"></a>
FatJet cuts are same as BDT (except for FatJet_pt), with additional muon cuts: 
1. FatJet_pt > 240
2. Muon_pt > 7
3. |Muon_eta| < 2.4
4. Muon_ip3d < 0.5
5. |Muon_dxy/Muon_dxyErr| > 2


## Variables plotted
1. FatJet_pt
2. FatJet_eta
3. FatJet_mass
4. FatJet_btagCSVV2
5. FatJet_btagDeepB
6. FatJet_msoftdrop
7. FatJet_btagDDBvL
8. FatJet_deepTagMD_H4qvsQCD 
9. LHE_HT (for sanity check)
10. Muon_pt
11. PV_npvs
12. PV_npvsGood
13. Muon_eta
14. Muon_ip3d
15. Muon_dxy/Muon_dxyErr

## Weights <a name="dataVsMC-Weights"></a>
Same LHE_HT weights are used as above with additional lumi and npvs weights provided by Brooks.
 
[lumi](https://github.com/chosila/htoaa/blob/extraBg/muontensor/MuonLtensor.p) and [npvs](https://github.com/chosila/htoaa/blob/extraBg/muontensor/MuonRtensor.p) weights

## Files used  <a name="dataVsMC-Files-used"></a>
The tighter version of the background MC skims were used: 
`/cms/data/store/user/abrinke1/NanoAOD/2018/MC/QCD/QCD_bEnriched/Nano25Oct2019/SkimsFatJet/QCD_bEnriched_nFat1_doubB_0p8_deepB_Med_massH_90_200_msoft_90_200_pT_240_Mu_pT_6_IP_2_softId.root`

`/cms/data/store/user/abrinke1/NanoAOD/2018/MC/QCD/QCD_BGenFilter/Nano25Oct2019/SkimsFatJet/QCD_BGen_nFat1_doubB_0p8_deepB_Med_massH_90_200_msoft_90_200_pT_240_Mu_pT_6_IP_2_softId.root`

Data: 
`/cms/data/store/user/abrinke1/NanoAOD/2018/data/ParkingBPH4/Run2018D-05May2019promptD-v1/SkimsFatJet/2018D_Parked_promptD-v1_200218_214714_Skim_nFat1_doubB_0p8_deepB_Med_massH_90_200_msoft_90_200_pT_240_Mu_pT_6_IP_2_softId.root`

## Workflow <a name="dataVsMC-Workflow"></a>
1. Data from root files loaded into multiple DataFrames
2. Cuts are applied to each variable. Events containing variables that do not pass cuts are also eliminated.
3. Max pt FatJets+corresponding fatjet variables and max pt Muons+corresponding muon variables placed into 1 DataFrame
4. LHE_HT weights, lumi weights, npvs weights added to corresponding events 
5. Ultimate weight calculated by LHE_HT weights * lumi weights * npvs weights
6. Histograms of each variable are calculated (ultimate weights applied here)

# Neural Network

## Replacements:
* FatJet n2b1 < 5 -> -2
* FatJet submass1 == -1 -> 0
* FatJet submass2 == -1 -> 0
* FatJet subtau1 == -1 -> 0
* FatJet subtau2 == -1 -> 0
* FatJet eta -> abs(eta)

## Cuts:
* FatJet pT > 170
* FatJet abs(eta) < 2.4
* FatJet DDBvL > 0.8
* FatJet DeepB > 0.4184
* FatJet msoft > 90
* FatJet mass > 90
* FatJet msoft < 200
* FatJet npvsG >= 1

### -Training only-
* GEN_b pT > 5
* GEN_b abs(eta) < 2.4
* GET_jet DeepB > 0.1241
* GEN_jet DeepFB > 0.277
* GEN_jet puid > 0
* Computed # of GEN bs with dR < 0.8 to one RECO FatJet = 4

### -Data only-
* event run#, luminosityBlock is in C2018.json

### -Non-training & non-pass plotting-
* Muon softId > 0.9
* Muon abs(eta) < 2.4
* Muon pT > 7
* Muon IP > 2
* Muon ip3d < 0.5

## Weights:
### -Non-training-
* Precalc Luminosity weights
* Precalc Pileup weights

### -MC only-
* NanoAOD Generator_Weight 

#### --Signal only--
* Hard-coded GGH HpT x-section rate

#### --BG only--
* Hard-coded LHE section weights