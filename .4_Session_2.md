# Session 2 - Channel network extraction

### Preliminary note 

Use **different output folders** for each tool run, so that you don't not overwrite files from previous work !!!

Use **different parameters** files for each tool run, so that you keep track of what you have already achieved.

### Channel network extraction

Based on the channel network parameters that you computed during the first session, you will create river sources points. It will allow you to select and extract rivers on which you will focus for further topographic analyses. 

1. Define the suitable parameters in the `channelExtraction.param` file and upload it in your `input` directory on the Pelican server.

2. Load the Python module when starting a new session: 

```bash
module load Python/2.7.14-foss-2017b
```

3. Run the "Channel Extraction" tool ([Documentation](https://lsdtopotools.github.io/LSDTT_documentation/LSDTT_channel_extraction.html)), preferably in a ne

```bash
# Set working directory
cd /home/elic/MY_LOGIN/LSDTopoTools/Git_projects/LSDTopoTools_ChannelExtraction/driver_functions_ChannelExtraction
# Run the Channel extraction tool
./channel_extraction_tool.exe /home/elic/MY_LOGIN/LSDTopoTools/Topographic_projects/inputs/ channelExtraction.param
```

A `csv` file containing the sources of the channel network is created in the output folder, with a name as `MY_DEM_NAME_ATSources.csv`.

4. Spatialise the points in QGIS.
5. Manually select the source points for rivers that you will focus on during further analyses.
6. Export the selection in a new `csv` file and upload it on the Pelican server in your input folder.

![Export-as-csv_](imgs/Export-as-csv.png)

7. Run the "Channel Extraction" tool again by defining the `channel heads fname` parameter as follows: the name of `csv` file, without the extension, containing the sources.

You now have extracted the channel network for a selection of rivers in your study area ! 

### Geomorphologic analyses

For the selection of rivers, you can produce various analyses: 

- Longitudinal profiles
- Transversal profiles
- Stream power
- Slope VS Drainage area plot
