Welcome to the UIoannina wiki!

#Data Analysis
Set-up enviroment:

``cmsrel CMSSW_8_0_7`` 

``cd CMSSW_8_0_7/src``

``cmsenv``

 Checkout ``l1t-integration-v62.0`` (Temporary)

``git clone https://github.com/gflouris/UIoannina/``

``scram b``

``Ntuples_Unpack_reEmulate.py`` under /test unpacks data, re-emualtes starting from BMTF inputs and creates nutples.

Line 18: reading ``.dat`` files from T0streamer.

Line 19: reading ``.root`` RAW files.


``emu_vs_hw.C`` under /macros/emudata/ produces the standard comparison plots.

##Find Run

Go to: https://cmswbm.web.cern.ch/cmswbm/

Click on 24h. Find a collisions run. Make sure it was running for ~hour. 

Check DQM online -> Workspace -> Everything -> L1T2016 -> L1TStage2BMTF

Check histograms.





##Crab Submit

Init proxy:

``GRID_voms_proxy_init``

Source crab3 script:

``source /cvmfs/cms.cern.ch/crab3/crab.sh``

Submit:

``crab submit -c crabConfig_Ntuples.py``

Status:

``crab status -d BMTF_Ntuples_Run274199/crab_BMTF_Ntuples2/``

Kill Jobs:

``crab kill -d BMTF_Ntuples_Run274199/crab_BMTF_Ntuples2/``

Crab3 Tutorial: https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookCRAB3Tutorial

#Create XML files for fw validation
Produce the ntuple from particle gun.

```
cd UIoannina/TrUpS/macros/root_to_xml/
mkdir ./output_xml (only the first time)
./root_to_xml.py
```

Edit root_to_xml.py:
```
fileName=[Input file]
name_of_xml=[Output xml file]
rw_ntuple( 0, NUMBER_OF_EVENTS, infile, out_tree_emu, out_tree_mp7 )
```
