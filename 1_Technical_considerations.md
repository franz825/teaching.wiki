# Technical considerations

In order to perform efficient topographic analyses, we will use the LSDTopoTools software. Its use will require a small learning curve, but you will quickly see its benefits. If not, try to perform the same analysis over such large areas manually in ArcGIS or QGIS, as efficiently as in command line via the terminal using the LSDTopoTools software... 

## LSDTopotools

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

## Server and SSH

### The client-server model and the Pelican server

The software is more efficiently and easier to use when deployed on a remote Linux server. A server is a piece of computer hardware that provides functionality for other programs or devices, called clients. This architecture is called the client–server model. Servers can provide various functionalities, often called "services", such as sharing data or resources among multiple clients, or performing computation for a client. A single server can serve multiple clients, and a single client can use multiple servers. Typical servers are database servers, file servers, mail servers, print servers, web servers, game servers, and application servers.

![client-server-illus](imgs/client-server-model.png)

The server that we will use during the practical sessions is the "Pelican" server, which is part of the [CISM](https://uclouvain.be/en/research/cism) (Center for High Performance Computing and Mass Storage) of the UCLouvain. The Pelican server will allow you to run LSDTopotools, but also provides Nextcloud and JupyterHub services. [Nextcloud](https://nextcloud.com/) is an open-source file hosting service (similar to Dropbox, OneDrive,...). [JupyterHub](https://jupyter.org/hub) is an open-source web application that allows you to create and share documents that contain live code, equations, visualizations and narrative text.

### SSH protocol and client

The connection between the client (you) and the server is done via the internet, which is an open and unsecured network by definition. In order to access the server in a secure way, all the transactions between the client and the server are done using a cryptographic network protocol, i.e. the Secure Shell (SSH). SSH refers both to the cryptographic network protocol and to the suite of utilities that implement that protocol. SSH uses the client-server model, connecting a Secure Shell client application, which is the end where  the session is displayed, with an SSH server, which is the end where the session runs. 

SSH clients are softwares which enable the user to connect to the server using the SSH protocol. Depending on the OS on which your machine is running, several SSH clients are possible. 

- On Windows: [MobaXterm](https://mobaxterm.mobatek.net/). 
- On Mac and Linux: [Termius](https://termius.com/) (also run on Windows but the free version has limited possibilities for file transfer).

## SSH clients

### On Windows

**Side note:** If you are working on a UCL desktop PC, simply open MobaXterm software (Search by name ou via "Menu Démarrer > Electricité")

To install MobaXterm on your machine, follow these steps:

1. Download MobaXterm **Portable Edition** software via this [link](https://mobaxterm.mobatek.net/download-home-edition.html). It is a portable terminal allowing you to easily connect to a remote server and transfer files from a local disk to the server, and vice-versa.
2. Extract it the zip file in a dedicated folder on your disk.
3. Run the `MobaXterm_Personal_20.4.exe` file. 

If you are kind of a geek person, you will directly see that this software offers plenty of possibilities, e.g. SSH, FTP, VNC connections, X11 servers… However, we are here only interested in the SSH component.

### On Mac / Linux

To install Termius on your Mac, download Termius for [Mac](https://termius.com/mac-os) and install it as a usual software (not a Mac user so can't help you more).

To install Termius on Linux, the easiest way is to install it from Snap via the terminal ([Instructions](https://snapcraft.io/install/termius-app/ubuntu)), or to download the `.deb` [here](https://termius.com/linux) and run it.

## Connection to the Pelican server

### On Windows

To connect to Pelican via SSH, follow these steps: 

1. Open the `MobaXterm_Personal_20.4.exe` file.

![MobaXterm_image](imgs/MobaXterm.png)

2. Go to the menu “Sessions > New Session”.

3. Select the “SSH” session and fill the "Basic SSH settings" as follows:

   | Setting          | Inside UCLouvain network | Outside UCLouvain network |
   | ---------------- | ------------------------ | ------------------------- |
   | Remote host      | pelican.cism.ucl.ac.be   | pelican                   |
   | Specify username | check                    | check                     |
   | Username         | *CISM_LOGIN*             | *CISM_LOGIN*              |

4. If your are **inside** the UCLouvain network, leave everything else as is, and click “OK”. 

![MobaXterm-session_image](imgs/session-params.png)

5. If you are **outside** the UCLouvain network, click on the "Network settings" tab and click on the "SSH gateway (jump host)" icon. 

![network-settings](imgs/network-settings.png)

6. In this tab, fill the following parameters and click "OK" to close the window and click "OK" to validate the session: 

   | Setting      | Outside UCLouvain network |
   | ------------ | ------------------------- |
   | Gateway host | gwcism.cism.ucl.ac.be     |
   | Username     | *CISM_LOGIN*              |

![jump-host](imgs/jump-host.png)

7. In order to open the session, MobaXterm first ask you the password for the gateway (`gwcism.cism.ucl.ac.be`) if you are outside the UCLouvain network:

![gwcism-password](imgs/gwcism-password.png)

8. And then prompt you the password for the Pelican server itself. Both passwords are the password of your CISM account. In a linux terminal, the cursor on screen will not move, and there is no indicator the password is being entered at all. This is intentional and serves as a security mechanism, unlike entering a password into a web form or a standard GUI login screen, which is typically masked as asterisks or bullets. The reason is rather simple, it provides no indication for how long a password is, offering some further obfuscation to password entry.

![pelican-password](imgs/pelican-password.png)

9. You are now connected to the Pelican server. You can then interact with the server by typing your first command, e.g. `pwd`.

The MobaXterm window has two panels. The left (white) panel has several tabs in the vertical axis. The *SFTP* tab is the file browser on the server. It allows you to create files and folders on the server, as well as upload and download files from and to the server. The *Sessions* tab contains the different saved sessions. The right (black) panel is the terminal, which allows you to can interact with the server using command lines. 

![mobaxterm-env](imgs/mobaxterm-session.png)*

### On Mac / Linux

1. Open Termius.

![termius-windows](imgs/termius-window.png)

1. 






## Install LSDTopotools and packages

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