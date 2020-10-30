# Technical considerations

In order to perform efficient topographic analyses, we will use the LSDTopoTools software. Its use will require a small learning curve, but you will quickly see its benefits. If not, try to perform the same analysis over such large areas manually in ArcGIS or QGIS, as efficiently as in command line via the Linux terminal using the LSDTopoTools software... 

## Setting up LSDTopotools

The LSDTopoTools software was developed by members of the Land Surface Dynamics (LSD) research group at the University of Edinburgh ([landing page](https://lsdtopotools.github.io/)).

The software aims to operate:

- As a framework for implementing the latest developments in topographic analysis.
- As a framework for developing new topographic analysis techniques.
- As a framework for numerical modelling of landscapes.
- To improve the speed and performance of topographic analysis versus other tools (e.g., commercial GIS software).
- To enable **reproducible** topographic analysis in the research context.

This software is constantly used for research and is regularly updated with new routines. Some popular techniques already implemented include:

- [Basic topographic analysis](https://github.com/LSDtopotools/LSDTopoTools_AnalysisDriver)
- [Channel network extraction from LiDAR data](https://github.com/LSDtopotools/LSDTopoTools_ChannelExtraction)
- [Chi analysis](https://github.com/LSDtopotools/LSDTopoTools_ChiMudd2014)
- [Calculation of erosion rates from cosmogenic nuclides](https://github.com/LSDtopotools/LSDTopoTools_CRNBasinwide)
- [Hilltop flow routing, and hillslope relief metrics](https://github.com/LSDtopotools/LSDTT_Hillslope_Analysis)
- [Topographic extraction of floodplains and terraces](https://github.com/LSDtopotools/LSDTopoTools_FloodplainTerraceExtraction)

This software is more efficiently and easier to use when deployed on a remote Linux server. Therefore, it requires to access it via a command-line interface, i.e. a terminal. 

### Connect to the Pelican server

If you are working on your personal machine, **inside the UCL wireless network**, follow these steps:

1. Download MobaXterm **Portable Edition** software via this [link](https://mobaxterm.mobatek.net/download-home-edition.html). It is a portable terminal allowing you to easily connect to a remote server and transfer files from a local disk to the server, and vice-versa.
2. Extract it the zip file in a proper folder of your Oasis personal drive (Z:/).
3. Run the MobaXterm_Personal_11.0.exe file. 

If you are working on a UCL desktop PC, open MobaXterm software (Search by name ou via "Menu Démarrer > Electricité")

![MobaXterm_image](imgs/MobaXterm.png)

If you are kind of a geek person, you will directly see that this software offers plenty of possibilities, e.g. SSH, FTP, VNC connections, X11 servers… However, we are here only interested to connect via SSH to the Pelican server from the [CISM](https://uclouvain.be/en/research/cism) (Calcul Intensif et Stockage de Masse) department at UCLouvain. To do so: 

1. Go to the menu “Sessions > New Session”.
2. Select the “SSH” session and fill the parameters:
   1. Remote host: pelican.cism.ucl.ac.be
   2. Check “Specify username”.
   3. Define username, i.e. the login from your CISM account.
   4. Leave everything else as is, and click “OK”. 

![MobaXterm-session_image](imgs/MobaXterm-session.png)

The left (white) panel is the file browser on the server. It allows you to create files and folders on the server, as well as upload and download files from and to the server. The right (black) panel is the terminal, which allows you to can interact with the server using command lines. 

3. You can now interact with the server by typing your first command, e.g. `pwd`.



### Install LSDTopotools and packages

In the terminal window, copy and paste and run the following lines, one at a time. Skip the ones beginning with hashtags, i.e. comments.

```bash
# Load Python module
module load Python/2.7.14-foss-2017b
# install typical config of LSDTopotools, by downloading setup file and running it. 
wget https://raw.githubusercontent.com/LSDtopotools/LSDAutomation/master/LSDTopoToolsSetup.py
python LSDTopoToolsSetup.py -id 1
# Install additional package. -CE stands for Channel Extraction
python LSDTopoToolsSetup.py -id 1 -CE 1
```

 The two last commands will take a bit of time to be executed... Begin to explore the DEM of your study area...

A new folder `LSDTopoTools` is created on your server space disk. It contains the source code of the software, i.e. `Git_projects` and topographic data, i.e. `Topographic_projects`. You can browse the file structure using the left pane of MobaXterm.



## Guidelines to use LSDTopoTools

### File structure

**/LSDTopoTools/Git_projects/**

| Subfolder                      | Use                         |
| ------------------------------ | --------------------------- |
| LSDTopoTools_AnalysisDrive     | Basic morphometric data     |
| LSDTopoTools_ChannelExtraction | Advanced channel extraction |
| LSDTopoTools_ChiMudd2014       | Chi analysis (slope/Area)   |

**/LSDTopoTools/Topographic_projects**/

| Subfolder           | Use                                               |
| ------------------- | ------------------------------------------------- |
| inputs              | To be created. Contains DTM and parameters files. |
| outputs             | To be created. Contains outputs created by tools. |
| Test_data           | Test data                                         |
| LSDTT_workshop_Data | Test data                                         |

### Parameters file

Parameters files are stored in inputs folders and named as follows: `MyParametersFile.param`. They always have the same structure. These files can be created or modified using Notepad. Save them as txt files but write the `.param` extension in the filename.

```paramfile
# These are parameters for the file i/o
# IMPORTANT: You MUST make the write directory: the code will not work if it doesn't exist.
read path: /LSDTopoTools/Topographic_projects/inputs
write path: /LSDTopoTools/Topographic_projects/outputs
read fname: vesdre-raw
write fname: vesdre-raw
channel heads fname: NULL

# Definition of the parameters to run a given script
parameter_name: parameter_value
...
...
```

- `read path` and `write path` define paths for inputs and outputs folders located in the `Topographic_projects` folder.
- `read fname` and `write fname` are usually the same, when inputs and outputs are stored in different folders. They define the prefix for inputs and outputs, i.e. the name of the input DEM, without the file extension.
- `channel heads fname` defines river sources, if you want to run the tool on a selection of rivers. 

### Run a tool

Specific explanations are detailed for each tool in the associated section. However, here is the general rule to run a tool. The example is done for the *Basic Metrics* tool. 

1. In the terminal, browse to the folder containing the executable file of the tool.
```bash
# Set working directory
cd /home/elic/MY_LOGIN/LSDTopoTools/Git_projects/LSDTopoTools_AnalysisDriver/Analysis_driver/
```
2. Construct the command as follows: Name of the executable file (`.exe` or `.out`) **+** Path to the input directory (containing the parameter file) **+** Name of the parameter file (located in the input folder). **Attention:** The output directory should be created before running the tool.

```bash
# Run the basic topographic metrics tool
./LSDTT_BasicMetrics.out /home/elic/MY_LOGIN/LSDTopoTools/Topographic_projects/campine-west/inputs/ campineBasicMetrics.param
```

3. Press "Enter" and wait... The larger the area and/or the finer the resolution, the longer it will last... However, some messages are printed in the terminal. Read them, especially if the tool crashes ! 