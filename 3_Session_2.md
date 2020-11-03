# Session 2 - Intro to shell and LSDTopoTools

## Objectives of the day

1. Communicate with the server | Learn the basics of the shell usage. 
2. Have a working infrastructure | Install LSDTopoTools. 
3. Learn the logic of LSDTopoTools | Run an basic analysis on example data.
4. Compute the river network of your study area | Create a proper parameter file that suits your needs.

## Intro to the shell

- A very short intro on the Linux terminal [here](https://www.digitalocean.com/community/tutorials/an-introduction-to-the-linux-terminal).
- A longer intro on the Linux terminal [here](https://ryanstutorials.net/linuxtutorial/). 

### Basic shell commands 

| Command                                   | Use                                  |
| ----------------------------------------- | ------------------------------------ |
| pwd                                       | Print current (working directory)    |
| ls *my_directory*                         | List files in a directory            |
| cd *my_path*                              | Define (go to) current directory     |
| cd                                        | Return to HOME directory             |
| cd ../                                    | Go to parent directory               |
| rm *my_file*                              | Remove file (**!no way back!**)      |
| mkdir *my_directory*                      | Create directory                     |
| rmdir -rf *my_directory*                  | Remove directory (**!no way back!**) |
| cp *path_to_source* *path_to_destination* | Copy file or folder                  |
| mv *path_to_source* *path_to_destination* | Move file or folder                  |
| `Ctrl-Shift-C`                            | Copy some text                       |
| `Ctrl-Shift-V`                            | Paste some text                      |

## The LSDTopoTools software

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

### Installation of LSDTopoTools

Using your SSH client, connect to the Pelican server. 

Load the required modules:
```bash
module purge
module load 2019b
module load ELIC_Python
module load CMake/.3.15.3-GCCcore-8.3.0
```
Return to (make sure your are in the) HOME directory:

```bash
cd
```
Create `lsdtt` directory and enter it:
```bash
mkdir lsdtt
cd lsdtt
```
Clone the Github repository:
```bash
git clone https://github.com/LSDtopotools/LSDTopoTools2
```
Go to `src` directory:
```bash
cd LSDTopoTools2/src
```
Open the `build.sh` file: 

```bash
vim build.sh
```

Add the following command as the first line of the file.

```bash
PREFIX="$(pwd)/.."
```
Compile the driver files:
```bash
sh build.sh
```
It will take some time... Once it is done, add the LSDTopoTools commands to the PATH:
```bash
PATH=${HOME}/lsdtt/LSDTopoTools2/bin:${PATH}
```
### Get the example data

To download the example data, execute the following lines. Return to HOME directory and enter the `lsdtt` directory:
```bash
cd 
cd lsdtt
```
Create the `data` directory:
```bash
mkdir data
cd data
```
Download data from Github repository, unzip and remove archive file:
```bash
wget https://github.com/LSDtopotools/ExampleTopoDatasets/archive/master.zip
unzip master.zip
mv ./ExampleTopoDatasets-master ./ExampleTopoDatasets
rm master.zip
```

### Add LSDTT variables to PATH

1. Open the `.bashrc` file in your HOME directory using the `vim` command.

```bash
cd 
vim .bashrc
```

2. Hit `i` on your keyboard to insert text.
3. Move within the file content using arrows of your keyboard (yes, that's old school ;-)) to place the cursor at the end of the file.
4. Add the following lines at the end of file. Use `Ctrl-Shift-V` to paste some text (to copy, use `Ctrl-Shift-C`).

```bash
load_LSDTopoTools()
{
  module purge
  module load 2019b
  module load ELIC_Python
  PATH=${HOME}/lsdtt/LSDTopoTools2/bin:${PATH}
}

```

3. Hit `Esc` on your keyboard to exit the *insert* mode.
4. Type `:wq` to *write* and *quit* the text editor.
5. Reload the `.bashrc` file.

```bash
source ./bashrc
```

### Directory structure 

After installing the software and getting the example data, you should end up with the following directory structure:

```
--| lsdtt
------| LSDTopoTools2
----------| subdirectories with source code and programs
------| data
----------| subdirectories with different projects
------| Other LSDTopoTools directories (e.g., LSDMappingTools, LSDTT_documentation)
```



## Basic example using LSDTT

Before running your own analyses, it is important to make sure that the program is properly installed and set up on the server. Let's begin by running LSDTT with the provided example data. More information about the basic usage of LSDTT is available [here](https://lsdtopotools.github.io/LSDTT_documentation/LSDTT_basic_usage.html).

1. At the beginning of each new session on the server, you should load the LSDTT *environment*, i.e. load modules and add LSDTT to PATH. To to that, simply type (because the function is stored in your `.bashrc` file, see "Add LSDTT variables to PATH"): 

```bash
load_LSDTopoTools
```

2. Navigate to the directory containing the example data:

```bash
cd
cd lsdtt/data/ExampleTopoDatasets/BasicMetricsData
```

3. If you have installed `LSDTopoTools` correctly, you should just be able to call `lsdtt-basic-metrics`:
```console
lsdtt-basic-metrics WA_BasicMetrics02.driver
```
4. Press "Enter" and wait... The larger the area and/or the finer the resolution, the longer it will last... However, some messages are printed in the terminal. Read them, especially if the tool crashes !

## How does LSDTT work ?

Starting from the basic example here above (all details [here](https://lsdtopotools.github.io/LSDTT_documentation/LSDTT_basic_usage.html)), the typical command of LSDTopoTools is composed of two parts:

```bash
lsdtt-basic-metrics WA_BasicMetrics02.driver
```

- `lsddtt-basic-metrics` is the name of the module of LSDTopoTools that you ask to run.
- `WA_BasicMetrics02.driver` is the name of the file containing the input parameters used by the module. The extension of the file is `.driver`.

Without any other parameters, you need to run the command in the folder that contains the parameters file. 

Open the `WA_BasicMetrics02.driver` file using the following commands:

```bash
# Make sure you are in the proper directory. If not, execute the line below
# cd lsdtt/data/ExampleTopoDatasets/BasicMetricsData
# Open the file
vim WA_BasicMetrics02.driver
```

The content of the `WA_BasicMetrics02.driver` file is the following:

```bash
# Parameters for extracting simple surface metrics
# Comments are preceeded by the hash symbol
# Documentation can be found at: https://lsdtopotools.github.io/LSDTT_documentation/LSDTT_basic_usage.html 

# These are parameters for the file i/o
read fname: WA
write fname: WA_SecondExample
channel heads fname: NULL

# Parameters for surface metrics
surface_fitting_radius: 11
print_slope: true
print_aspect: true
print_curvature: true
print_tangential_curvature: true

```

In this example with such parameters, it is assumed that: 

- Input DEM and parameters file should be located in the directory in which you run the command. 
- Outputs will be created in the same current directory.
- `WA` is the name of the DEM, without the `.bil` extension.
- The outputs will have a prefix as `WA_SecondExample`.
- Four outputs are created, using a given surface fitting radius: slope, aspect, curvature and tangential curvature.

Parameters documentation can be found [here](https://lsdtopotools.github.io/LSDTT_documentation/LSDTT_basic_usage.html#_analysis_options_for_the_lsdtt_basic_metrics_program). 

### Parameters file

Parameters files are named as follows: `MyParametersFile.driver`. They always have the same structure. These files can be created or modified using e.g. Notepad or directly via the terminal using `vim`. In Notepad, save them as txt files but write the `.driver` extension in the filename.

A slightly more robust and versatile parameter file regarding inputs and outputs management, would be the following:

```bash
# These are parameters for the file i/o
# IMPORTANT: You MUST make the write directory: the code will not work if it doesn't exist.
read path: /lsdtt/data/inputs
write path: /lsdtt/data/outputs
read fname: mnt-vesdre
write fname: mnt-vesdre
channel heads fname: NULL

# Definition of the parameters to run a given script
parameter_name: parameter_value
...
...
```

- `read path` and `write path` define paths for inputs and outputs folders located in the `data` folder. 
  **Attention:** The output directory should be created before running the module.
- `read fname` and `write fname` are usually the same, when inputs and outputs are stored in different folders. They define the prefix for inputs and outputs, i.e. the name of the input DEM, without the file extension.

## Data transfer

Data transfer can be done in the two *directions*, i.e. download data from the server to your local drive (outputs) and upload data from your local drive to the server (i.e. parameters files, river junctions,..).

### On Windows

In the MobaXterm interface, you can simply download and upload files using the file browser on the left panel. Use the buttons on the top of the file browser or right-click on files and folders.

![mobaxterm-sftp](imgs/mobaxterm-sftp.png)

### On Mac / Linux 

There is no GUI for file transfer in Terminus. Instead, you have two possibilities: 

- Use Nextcloud with a mounted external storage. See the document `1_Technical_resources` for more info.
- Use a local session of the terminal (using the `+` in the Menu bar) to execute this type of commands: 

````bash
scp -r -oProxyCommand="ssh -W %h:%p MY_LOGIN@gwcism.cism.ucl.ac.be" MY_LOGIN@pelican.cism.ucl.ac.be:PATH_TO_FOLDER_ON_THE_SERVER/* PATH_TO_FOLDER_ON_LOCAL_MACHINE
````

![terminus-local-terminal](imgs/terminus-local-terminal.png)

## A first topographic analysis of your study area

### Get the DEM of your study area


