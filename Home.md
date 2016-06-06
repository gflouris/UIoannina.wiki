Welcome to the UIoannina wiki!

#Data Analysis
Set-up enviroment:

``cmsrel CMSSW_8_0_2`` 

``cd CMSSW_8_0_2/src``

``cmsenv``

``git clone https://github.com/gflouris/UIoannina/``

 Checkout ``l1t-integration-v62.0`` (Temporary)

``scram b``

``Ntuples_Unpack_reEmulate.py`` under /test unpacks data, re-emualtes starting from BMTF inputs and creates nutples.

Line 18: reading ``.dat`` files from T0streamer.

Line 19: reading ``.root`` RAW files.


``emu_vs_hw.C`` under /macros/emudata/ produces the standard comparison plots.