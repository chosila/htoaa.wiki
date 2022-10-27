
 **Table of Contents**

* [BDT](#BDT) 
  * [Hyperparameters](#Hyperparameters)
  * [Cuts](#Cuts)
  * [Training Variables](#Training-Variables)
  * [Weights](#Weights)
  * [Replacements] (#bdt-replacements)
  * [Files used](#Files-used) 
  * [Performance](#Performance)
  * [Workflow](#Workflow)
* [Data Vs MC](#Data-Vs-MC)
  * [Cuts](#dataVsMC-Cuts)
  * [Variables plotted](#Variables-plotted)
  * [Weights](#dataVsMC-Weights)
  * [Ratio plots](#BDT-ratio-plots)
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

Note: currently I am using the baseline + high discriminatory to match Brooks' NN

## Weights

Only LHE weights are used. 
1. ggH MC:  

Cross section: 43920 fb (for 100% H --> aa --> 4b branching)
DAS name: privately produced
  - UL [SUSY\*HToAATo4B_M-\*_TuneCP5_13TeV_madgraph_pythia8](https://cmsweb.cern.ch/das/request?view=list&limit=50&instance=prod%2Fglobal&input=dataset%3D%2FSUSY*HToAATo4B_M-*_TuneCP5_13TeV_madgraph_pythia8%2FRunIISummer20UL18NanoAODv9-106X_upgrade2018_realistic_v*%2FNANOAODSIM)

[GGH weight code](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L345)  
wgt = 3.9 - 0.4*log(FatJet_pt)/log(2)  
wgt < 0.1 --> 0.1



2. BGenFilter: 

DAS name: [QCD_HT\*to\*_BGenFilter_TuneCP5_13TeV-madgraph-pythia8](https://cmsweb.cern.ch/das/request?view=list&limit=50&instance=prod%2Fglobal&input=dataset%3D%2FQCD_HT*to*_BGenFilter_TuneCP5_13TeV-madgraph-pythia8%2FRunIISummer20UL18NanoAODv9-106X_upgrade2018_realistic_v*%2FNANOAODSIM)
RunIISummer20UL18NanoAODv9-106X_upgrade2018_realistic_v16_L1v1-v1

[BGen weights code](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L349)## 

| LHE_HT Range | Weight | Cross section (fb) |
|----------|-------|--------------------|
| 200-300 | 1 | 111800000 |
| 300-500 | 0.259 | 28070000 |
| 500-700 | 0.0515 | 3082000 |
| 700-1000 | 0.01666 | 724200 |
| 1000-1500 | 0.00905 | 138200 |
| 1500-2000 |  0.003594 | 13610 |
| 2000-Inf | 0.001401 | 2909 |

Xsec_wgt = 21.56
QCD Correction:  
wgt = 4.346 - 0.356*log(LHE_HT)/log(2). 
wgt < 0.1 --> 0.1  

final_weights = LHE_weights\*QCD_corrections\*Xsec_wgt

3. bEnriched: 

DAS name: [QCD_bEnriched_HT\*to\*_TuneCP5_13TeV-madgraph-pythia8](https://cmsweb.cern.ch/das/request?view=list&limit=50&instance=prod%2Fglobal&input=dataset%3D%2FQCD_bEnriched_HT*to*_TuneCP5_13TeV-madgraph-pythia8%2FRunIISummer20UL18NanoAODv9-106X_upgrade2018_realistic_v*%2FNANOAODSIM)

[bEnr weights code](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L375)

| LHE_HT Range | Weight | Cross section (fb) |
|----------|-------|--------------------|
| 200-300 | 1 | 80430000 |
| 300-500 | 0.33 | 16620000 |
| 500-700 | 0.034 | 1487000 |
| 700-1000 | 0.034 | 296000 |
| 1000-1500 | 0.024 | 46610 |
| 1500-2000 |  0.0024 | 3720 |
| 2000-Inf | 0.00044 | 646.2 |

Xsec_wgt = 8.20
QCD Correction:  
wgt = 4.346 - 0.356*log(LHE_HT)/log(2). 
wgt < 0.1 --> 0.1  

final_weights = LHE_weights\*QCD_corrections\*Xsec_wgt

4. QCD Inclusive: 

DAS name: [QCD_HT\*to\*_TuneCP5_13TeV-madgraphMLM-pythia8](https://cmsweb.cern.ch/das/request?view=list&limit=50&instance=prod%2Fglobal&input=dataset%3D%2FQCD_HT*to*_TuneCP5_13TeV-madgraphMLM-pythia8%2FRunIISummer20UL18NanoAODv9-106X_upgrade2018_realistic_v*%2FNANOAODSIM)
  - May also want to investigate [QCD_HT*to*_TuneCP5_PSWeights_13TeV-madgraph-pythia8](https://cmsweb.cern.ch/das/request?view=list&limit=50&instance=prod%2Fglobal&input=dataset%3D%2FQCD_HT*to*_TuneCP5_PSWeights_13TeV-madgraph-pythia8%2FRunIISummer20UL18NanoAODv9-106X_upgrade2018_realistic_v*%2FNANOAODSIM)

Incl weights code???

| LHE_HT Range | Weight | Cross section (fb) |
|----------|-------|--------------------|
| 200-300 | ? | 80430000 | 1547000000 |
| 300-500 | ? | 16620000 | 322600000 |
| 500-700 | ? | 1487000 | 29980000 |
| 700-1000 | ? | 296000 | 6334000 |
| 1000-1500 | ? | 46610 | 1088000 |
| 1500-2000 |  ? | 3720 | 99110 |
| 2000-Inf | ? | 646.2 | 20230 |

Xsec_wgt = ???
QCD Correction: ??? 
wgt = ???

final_weights = ???


5. TTBar Jets: 

Cross section: 831760 fb
DAS name: [TTJets_TuneCP5_13TeV-amcatnloFXFX-pythia8](https://cmsweb.cern.ch/das/request?view=list&limit=50&instance=prod%2Fglobal&input=dataset%3D%2FTTJets_TuneCP5_13TeV-amcatnloFXFX-pythia8%2FRunIISummer20UL18NanoAODv9-106X_upgrade2018_realistic_v*%2FNANOAODSIM)

[TTbar weight code ](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L402)  
wgt = 831760.0 / 10244307

6. ZJets:  

DAS name: [ZJetsToQQ_HT-\*to\*_TuneCP5_13TeV-madgraphMLM-pythia8](https://cmsweb.cern.ch/das/request?view=list&limit=50&instance=prod%2Fglobal&input=dataset%3D%2FZJetsToQQ_HT-*to*_TuneCP5_13TeV-madgraphMLM-pythia8%2FRunIISummer20UL18NanoAODv9-106X_upgrade2018_realistic_v*%2FNANOAODSIM)

[ZJets weight code](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L405)
  
| LHE_HT Range | Weight | Cross section (fb) |
|----------|-------|--------------------|
| 400-600 | 145400/16704355 | 145400 |
| 600-800 | 34000/14642701 | 34000 |
| > 800 | 18670/10561192 | 18670 |

7. WJets:  

DAS name: [WJetsToQQ_HT-\*to\*_TuneCP5_13TeV-madgraphMLM-pythia8](https://cmsweb.cern.ch/das/request?view=list&limit=50&instance=prod%2Fglobal&input=dataset%3D%2FWJetsToQQ_HT-*to*_TuneCP5_13TeV-madgraphMLM-pythia8%2FRunIISummer20UL18NanoAODv9-106X_upgrade2018_realistic_v*%2FNANOAODSIM)

[WJets weight code ](https://github.com/chosila/htoaa/blob/extraBg/dataManager.py#L415)

| LHE_HT Range | Weight | Cross section (fb) |
|----------|-------|--------------------|
| 400-600 | 315600/10071273 | 315600 |
| 600-800 | 68570/15298056 | 68570 |
| > 800 | 34900/14627242 | 34900 |



## Replacements  <a name="bdt-replacements"></a>
FatJet subJetMass(1) == -1 --> 0  
FatJet subJetMass(2) == -1 --> 0  
FatJet SubJetTau(1) == -1 --> 0  
FatJet subJetTau(2) == -1 --> 0  

## Files used 
Signal MC: 
1. ggH_HPT (`/cms/data/store/user/mcmaster/GGH_HPT.root`) 

link to background MC and data can be found at: [https://github.com/chosila/htoaa/blob/extraBg/htoaaRootFilesLoc.py](https://github.com/chosila/htoaa/blob/extraBg/htoaaRootFilesLoc.py)




## Performance 
Using the baseline + high discriminatory variables:   
ROC plots, BDT Scores: [http://hep.baylor.edu/chosila/htoaa/BDT/makeBDTHigh.html](http://hep.baylor.edu/chosila/htoaa/BDT/makeBDTHigh.html)

train set auc: 0.92972

test set auc: 0.92619

difference: 0.00353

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
FatJet cuts are same as BDT (except for FatJet_pt), with additional muon cuts + PV_npvsGood: 
1. FatJet_pt > 170
2. Muon_pt > 7
3. |Muon_eta| < 2.4
4. Muon_ip3d < 0.5
5. |Muon_dxy/Muon_dxyErr| > 2
6. PV_npvsGood >= 1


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
16. SubJet_mass(1)
17. SubJet_mass(2)
18. SubJet_tau1(1)
19. FatJet_n3b1
20. FatJet_tau2
21. SubJet_n2b1(1)
22. SubJet_pt(1)|FatJet_pt
23. SubJet_pt(2)|FatJet_pt
24. SubJet_btagDeepB(2)
25. SubJet_tau1(2)
26. Sensitivity (with backgrounds separated - still working on how to calculate the actual number for sensitivity when backgrounds are separated)

## Weights <a name="dataVsMC-Weights"></a>  

Parked data final_weight = 7.1055

Same LHE_HT weights are used as above with additional lumi and npvs weights provided by Brooks.
 
[lumi](https://github.com/chosila/htoaa/blob/extraBg/muontensor/MuonLtensor.p) and [npvs](https://github.com/chosila/htoaa/blob/extraBg/muontensor/MuonRtensor.p) weights

## Ratio Plots <a name="BDT-ratio-plots"></a>  
ratios are calculated with (MC - data)/MC.  
Empty MC bins: ratio ==> zero (following root).


## Files used  <a name="dataVsMC-Files-used"></a>
same files as BDT training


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