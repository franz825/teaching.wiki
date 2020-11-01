# Session 1 - Introduction and Channel network extraction

## Preliminary notes

### Be efficient

- In order to make your analysis easily reproducible and efficient, please follow the following rules: 
  1. Copy each command executed in the Linux terminal in a "log book". 
  2. Keep track of the various input parameters (drainage area, pixel threshold,...) that you use.
  3. Give a proper name to your successive input parameter files and output folders.

### Using QGIS

- If you create new DEM files to be processed by the LSDTopoTools software, always save them in the `.bil` format.
- QGIS works with [EPSG identifiers](https://epsg.io/) to define projections. And everybody should use them as a reference... ;-) 
  - The UTM 32N coordinate system is EPSG:32631.
  - The WGS 1984 coordinate system is EPSG:4326.

### Using the Linux terminal

- The prefix of the directory structure is the following: `/home/elic/MY_LOGIN`
- Always load the Python module when starting a new session: 

```bash
module load Python/2.7.14-foss-2017b
```

- In all the command lines that you need to copy and paste in the terminal:
  1. You need to **replace** `MY_LOGIN` by **your login**.
  2. You need to properly define the **path to the parameters file** according to your file structure.

### Data 

All the data are stored on the OASIS shared drive from the university. In the computer rooms of the faculty, the path is; `Y:/SC/LGEO2240`.

Instructions to connect to the OASIS shared drive from outside the UCL network are available [here](https://intranet.uclouvain.be/fr/myucl/services-informatiques/service-fichier-groupe.html). The adresse of the drive is: `\\oasis.uclouvain.be\dfs\groups\d\did-SST-Commun\LGEO2240`

## DEM handling

To visualise the DEM of your study area, we will use [QGIS](https://www.qgis.org/en/site/), in order to discover a new GIS environment, which is free and open source...

1. Load the DEM in your QGIS project. 

2. Draw transversal profiles to capture the global topography of the area, using the plugin "Profile tool". Export the output into a text file and process it in Excel or R.

3. Define plausible values for the three following parameters, that would theoretically be suitable for hydrological analyses:

   1. Minimum catchment area.
   2. Maximum catchment area.
   3. Threshold value of flow accumulation for river initiation.

   These values will be used to extract the channel network and catchment extents by LSDTopoTools.

4. Convert these area values in a number of pixels, according the DEM resolution.

## DEM upload to Pelican server

In MobaXterm:

1. Create an input folder in the `Topographic_projects` folder.
2. Use MobaXterm to upload the DEM file (`.bil`) in the input folder.

## Extract basic topographic metrics and channel network

### Run the basic metrics tool

The aim is (1) to compute various metrics and hydrological outputs to get a first idea of the study area, and (2) to tune the values for minimum and maximum catchment areas as well as the threshold value for river initiation. 

To achieve this goal, you basically need to :

1. In the parameters file, i.e. `basicMetrics.param` available on Moodle, define the three parameters which determine the size of river catchments and river initiation threshold, i.e.  `minimum_basin_size_pixels`,`maximum_basin_size_pixels`, and `threshold_contributing_pixels`.
2. Run the *Basic Metrics* tool ([documentation](https://lsdtopotools.github.io/LSDTT_documentation/LSDTT_basic_usage.html)) using the two following lines: 


```bash
# Set working directory
cd /home/elic/MY_LOGIN/LSDTopoTools/Git_projects/LSDTopoTools_AnalysisDriver/Analysis_driver/
# Run the Basic metrics tool
./LSDTT_BasicMetrics.out /home/elic/MY_LOGIN/LSDTopoTools/Topographic_projects/inputs/ basicMetrics.param
```

Once it has successfully run (and parameters are in the range of what computationally possible for LSDTopoTools), download the output files to your local disk and open them in QGIS.

The channel network is contained in a csv file. Each line is a point of the network, characterised by its coordinates. See *Additional Resources* section to spatialise it.

### Explore the results...

Browse channel network, topographic metrics, e.g. slope, aspect...

- Convert river catchments from raster to shapefile.
- Are the river network properly generated ? 
- Is the channel network reflecting the reality ? 
- Are the river sources "too low" or "too high" in the landscape ? 
- Do you need to increase or decrease the river initiation threshold ?
- Are river catchments properly generated ? 
- Do you need to increase/decrease the minimum and maximum catchment areas ?

### Sensitivity analysis 

Based on this assessment, modify the parameter file `basicMetrics.param` to get suitable results regarding catchment extents and channel network. You can set *False* to parameters which create slope, curvature,... The latter will not be modified during your sensitivity analysis as they are only based on the DEM. It will also save processing time. 

Perform the sensitivity analysis on the parameters until you get a satisfying result.

Once you found the right parameters and got a proper channel network and catchment extents, you are done with Session 1...  If you have time, you can explore the channel network topography.

### Explore channel network topography

Based on the extracted channel network and the various topography metrics created by LSDTopoTools, you can plot longitudinal profiles, plot metrics against downstream distance,...