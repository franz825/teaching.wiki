# Session 3 - Geomorphologic analyses

In the previous sessions, you were able to automatically extract several outputs only based on a digital elevation model of your study area. 

**Raster data**

- Filled DEM
- Slope
- Curvature
- Aspect
- Drainage area
- Distance from outlet
- River catchments

**Point-based data** (i.e. csv or geojson files) 

- Channel network
- River junctions

Based on these datasets, you are now able to produce a comprehensive geomorphologic analysis of your study area... For a selection of rivers and associated catchments, you can produce several results: 

- Longitudinal profiles
- Transversal profiles
- Stream power
- Slope VS Drainage area plots
- Hypsometric curves
- Landscape classification (optional)



## Hypsometric curves

Following Strahler (1952), the hypsometric curve relates horizontal cross-sectional area of a drainage basin to relative elevation above basin mouth. As both parameters (in x and y) are dimensionless, curves can be described and compared irrespective of basin size or shape. In other words, it describes the relative proportion of the watershed area that lies at or above a given height relative to the total relief of the watershed (Luo, 1998). Differences in the shape of the curve are related to the degree of disequilibrium in the balance of erosive and tectonic forces (Weissel and Pratson, 1994).

![hypsometric-curves](imgs/hypsometric-curves.png)

**References**

Luo, W. (1998). Hypsometric analysis with a geographic information system. *Computers & Geosciences*, *24*(8), 815-821.

Strahler, A.N. (1952). Hypsometric (area-altitude) analysis of erosional topography. Geological Society of America Bulletin, 63, 1117-1142.

Weissel, J.K., Pratson, L.F. (1994). The length-scaling properties of topography. Journal of Geophysical Research, 99, 13997-14012.

### To compute hypsometric curves in QGIS

In QGIS, use the *Hypsometric curves* toolbox available in the QGIS processing tools Raster terrain analysis".

1. Define the digital elevation model.
2. Define the "Boundary layer" parameter. It defines the limits of the river catchment of interest. It can be either a single polygon shapefile or a selected polygon in a multi-polygon shapefile. You can also loop on all the polygons of one given shapefile.
3. Importantly, define the "step" parameter. It defines the increment for the elevation, from the lowest to the highest point of the river catchment. 
4. You can also consider to check the box "Use % of are instead of absolute value", in order to have a relative hypsometric curve and to allow comparison between catchments. 

![hypsometric-curves-qgis](imgs/hypsometric-curves-qgis.png)
The output is a ``csv `` file, which contains the binned values for catchment area and elevation. You can use this table to plot hypsometric curves.

## Landscape classification

Landscape classification might highlight geographic patterns or geomorphologic features only based on topographic metrics.  We typically perform such a classification based on 4 variables as inputs: 

- Elevation
- Slope
- Aspect
- Topographic wetness index

In order to compute a landscape classification in QGIS, you can use the toolbox *K-means Clustering for Grids* available in the processing tools "SAGA > Image analysis".

1. Grids: the rasters defining your variables

2. Clusters: the number of clusters you want in your classification. A small sensitivity analysis might be needed...

3. Maximum iterations: 5 (?). The more, the longest the analysis.

4. Normalise: check.

5. Old version: check.

![landscape-classification](imgs/Landscape-classification.png)