# Additional resources

## Basic Linux commands 

You will normally not need these Linux commands if you use MobaXterm, but here are some basic commands.

| Command                | Use                               |
| ---------------------- | --------------------------------- |
| pwd                    | Print current (working directory) |
| rm my_file             | Remove file (!no way back!)       |
| mkdir my_directory     | Create directory                  |
| rmdir -rf my_directory | Remove directory (!no way back!)  |
| ls my_directory        | List files in a directory         |
| cd my_path             | Define current directory          |
| cd ../                 | Go to parent directory            |

- A very short intro on the Linux terminal [here](https://www.digitalocean.com/community/tutorials/an-introduction-to-the-linux-terminal).
- A longer intro on the Linux terminal [here](https://ryanstutorials.net/linuxtutorial/). 

## MobaXterm tips and hints

- When you download files from the server (**do not "Drag and drop"**):
  1. Select them manually.
  2. Right-click and select "Download".
  3. Choose a directory.
- To paste a copied text line, simply right-click in the terminal window, where you would write the text line.
- To visualise or edit text files from the server: 
  1. In the file browser of MobaXterm software, double-click on the file. It will be opened in Notepad.
  2. View and/or edit it.
  3. Save the file and select "Yes" when the following screen appears. It will upload the modified file directly on the server.

![Save-files_image](imgs/Save-file.png)

## QGIS tips and hints

### Install plugins in QGIS

1. Go to menu "Plugins > Manage and install plugins".
2. Browse the plugins and install the ones needed, e.g. "Profile tools" or "Base layers".
   ![Plugins_image](imgs/Plugins.png)
3. Plugins are now accessible either in the menu "Plugins" or in the other menus, e.g. "Processing".

### Crop DEM

1. Open the DEM in QGIS.
2. Select the tool "Clip Raster by Extent" in the menu "Raster > Extraction".
3. Fill the toolbox. You can either define the extent interactively by drawing a rectangle in the dataframe or use a shapefile. 
4. Export the result in the **.bil format**.

### Use Profile tool

1. In the table of contents of QGIS, select the DEM layer.
2. Open "Profile tool " via the menu "Plugins".
3. Click on the button "Add Layer", to define the DEM from which you will extract elevation.
4. In the "Options" panel, define "Selection" as "Temporary polyline".
5. Interactively draw a line on the DEM to define the extent of the topographic profile. You can also use polyline shapefiles. 
   ![Profile-tool_image](imgs/Profile-tool.png)
6. Once the profile is ok, open the "Table" tab. 
7. Click on "Copy to clipboard (with coordinates)".
8. Open Excel and paste the profile. 
9. Headers of columns are: "Distance" / "Longitude" / "Latitude" / "Elevation".
10. You can now plot the profile directly within Excel, and eventually save the table.

### Add text-delimited layers

Based on a csv file containing coordinates, you can create a layer to be spatialised in QGIS, e.g. channel network outputs from LSDTopoTools.

1. Open the tool 'Add delimited text layer' in the menu "Layer > Add Layer".
2. Browse to find the csv file containing coordinates to be spatialised.
   1. Select **csv file format** just below where you select the file.
   2. You need to check on the **X Field** and **Y Field** entries to make sure that they are correct!
   3. Define the correct coordinate system, in which points are defined.
   4. Click on the button "Add".
   5. A temporary point layer is created. You need to save it to a permanent file if needed.

![Delimited-text-layer_image](imgs/Text-delimited-layer.png)

### Convert raster to vector

This tool is useful to create polygons defining the extent of river catchments, because LSDTopoTools provides a raster as output.
1. Open the "Polygonize" tool in the menu "Raster > Conversion".

2. Define which raster you need to process and run...

  ![Polygonize_image](imgs/Polygonize.png)

### Extract values of rasters to points

You can extract raster values at the location of points, defined by a shapefile. To do so, use the tool "Add raster values to poitns", available in the menu "Processing > Toolbox". Either search by name or find in the the toolbox structure: SAGA > Vector / Raster.

![ExtractValuesToPoints](imgs/ExtractValuesPoints.png)

### Add base layers

You can add base layers, e.g. OpenStreetMap, using the plugin "OpenLayers Plugin", in QGIS 2.18 (as in the UCL computer rooms).

1. Install the plugin via the Plugin Menu.
2. Activate base layers via the menu "Internet > OpenLayers Plugin".

If you use QGIS 3.4, the plugin to be intalled is "QuickMapServices", available in the menu "Web".

## LSDTopoTools tips

LSDTopotools requires DEM in `bil` format, projected in the UTM coordinate system. The easiest way to properly format files is using the following procedure.

```bash
# Project DEM into UTM projection
gdalwarp -t_srs '+proj=utm +zone=31 +datum=WGS84' -ot Int16 -of ENVI -dstnodata -9999 -tr 10 10 -r bilinear input_filename.tif output_filename.bil
# Convert the DEM into a ENVI BIL format
gdal_translate -of ENVI dem-input.tif dem-output.bil
```

More info [here](https://lsdtopotools.github.io/LSDTT_documentation/LSDTT_introduction_to_geospatial_data.html). 