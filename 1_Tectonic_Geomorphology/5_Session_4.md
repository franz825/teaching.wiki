# Session 4 - Chi analysis

## Chi analysis

Documentation: https://lsdtopotools.github.io/LSDTT_documentation/LSDTT_chi_analysis.html

To install the Chi analysis module of LSDTopotools, type the following commands in your terminal in MobaXterm: 

```bash
# Load python module
module load Python/2.7.14-foss-2017b
# Move to Home directory
cd
# Install Chi analysis package
python LSDTopoToolsSetup.py -id 0 
```



Run the tool

```console
# Set directory of Chi Analysis module
cd /home/elic/MY_LOGIN/LSDTopoTools/Git_projects/LSDTopoTools_ChiMudd2014/driver_functions_MuddChi2014/
# Run the Chi analysis module
./chi_mapping_tool.exe /home/elic/MY_LOGIN/LSDTopoTools/Topographic_projects/campine/inputs chiAnalysis.param
```