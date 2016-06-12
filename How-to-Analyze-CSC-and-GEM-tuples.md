## Setup your area
First download the repository (this does not have to be in a CMSSW area)  
No need to `scram b`  
## Setup submodules 
`git submodule init`   
`git submodule update`   
`cd gem-light-dqm/gemtreewriter/`   
`make`   
`cd ../..`   
##Setup library
`cd GEMCSCTupleAnalysis/`  
`make`  
##Setup work area
Go to a work directory, for these instructions GEMLIBPATH is the full path to wherever you built `GEMCSCTupleAnalysis`  
Add the following to your rootlogon.C:  
`gSystem->Load("GEMLIBPATH/libCSCTupleAnalysis.so");`  
Then execute the following:  
`ln -s GEMLIBPATH/data .`  
`ln -s GEMLIBPATH/macros .`   
`ln -s GEMLIBPATH/../gem-light-dqm/gemtreewriter/bin/unpacker .`   
##Unpack GEM info
`./unpacker Scan_10472_Fri_Jun_10_13-16-36_2016.dat Scan_10472_Fri_Jun_10_13-16-36_2016.raw.root > out.txt`  
##Analyze CSC and GEM info
`root -b -q 'macros/PlotCSCAndGEM.C+("csc_00000001_EmuRUI01_Monitor_000_160610_131834_UTC_tight.root","Scan_10472_Fri_Jun_10_13-16-36_2016.raw.root")'`  
Here the "csc_..." file is the CSC tuple, as made in "CSCDigiTuples." The "Scan...raw.root" is the unpacked GEM file.


