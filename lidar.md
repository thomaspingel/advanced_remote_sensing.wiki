# Getting Data
* National Map 
* USGS Lidar Explorer Map
  * https://apps.nationalmap.gov/lidar-explorer/#/
* USGS direct download
  * https://s3-us-west-2.amazonaws.com/usgs-lidar-public/MT_Statewide_P2_5_2020%22
* NOAA Lidar
* OpenTopography - https://portal.opentopography.org/datasets.  Create a free account using your university ID.  

# To Add:
* https://eptium.com/

### Getting Started
Lidar is a laser scanning technology used to create 3D models of both interior and exterior spaces.  The laser scanners themselves can be flown on an [aerial platform](https://www.sanborn.com/aerial-lidar) such as an airplane or helicopter (ALS), [mounted on a drone](https://doi.org/10.3390/drones3020035) (DLS), mounted on tripods [for terrestrial use](https://doi.org/10.1016/j.isprsjprs.2016.01.006) (TLS), or mounted on another [mobile system](https://doi.org/10.3390/f7060127) like a backpack (MLS).  The outputs of such systems are called [point clouds](https://en.wikipedia.org/wiki/Point_cloud), which usually consist of millions or billions of irregular individual points along the surfaces of the study area.  Point clouds are often processed to create [3D meshes](https://en.wikipedia.org/wiki/Polygon_mesh), which are "solid" digital models.  Aerial lidar data generally has a resolution of 5-15 points per square meter, while terrestrial scanners may produce hundreds or thousands of points per square meter.  Lidar data is generally distributed as binary [LAS files](https://en.wikipedia.org/wiki/LAS_file_format) or compressed versions called [LAZ files](https://www.usgs.gov/news/3d-elevation-program-distributing-lidar-data-laz-format).  There are many alternative formats as well, some using simple CSV-style encoding.  Lidar data will always include the 3D positions of each point (x,y,z) but may also contain much additional ancillary information, including the intensity of the return, a color value, and a number of other attributes.

#### To get started learning about lidar the following resources may be helpful:
* Pingel delivers three lectures on lidar in GEOG 4404 (Geovisualization)
     * [1 - Definitions, Data Sources, and Visualization](https://youtu.be/LKCkq4YjyLs)
     * [2 - Lidar Products](https://youtu.be/vPUx1Eg1SRk)
     * [3- Advanced Lidar Visualization](https://youtu.be/vetFaZU32hQ)
* The USGS publishes a viewer of terrain / lidar data at https://apps.nationalmap.gov/3depdem/
* NOAA has a [great introductory video on lidar](https://coast.noaa.gov/digitalcoast/training/intro-lidar.html) that takes about an hour to watch.
* CNRE's own John McGee has an [Online Tutorial Series on Lidar and Drones](https://virginiaview.cnre.vt.edu/videos/)
* Virginia's complete lidar dataset is [available online](https://vgin.maps.arcgis.com/home/item.html?id=1e964be36b454a12a69a3ad0bc1473ce), and individual tiles and be downloaded.  All US data is available via the [National Map]().
* When getting started, it may be easiest to use the open-source software [CloudCompare](https://www.danielgm.net/cc/).  Dr. Pingel an [introductory video](https://youtu.be/QVuIuCUsU9g), as well as a [number of additional tutorials](https://github.com/thomaspingel/neil/wiki/CloudCompare-(CC)) to support learning various operations.
* We also do a fair bit of work in lidar visualization and processing with Python / [laspy](https://laspy.readthedocs.io/en/latest/) / [neilpy](https://github.com/thomaspingel/neilpy), [lastools](https://rapidlasso.com/lastools/), [PDAL](https://pdal.io/), [Potree](https://www.nearearthimaginglab.org/potree/), and [ArcGIS Pro](https://pro.arcgis.com/en/pro-app/latest/help/data/las-dataset/use-lidar-in-arcgis-pro.htm). 
* A very exciting new development is that all US lidar data is now hosted via Microsoft's Planetary Computer.  Please see [this example notebook](https://planetarycomputer.microsoft.com/dataset/3dep-lidar-copc#Example-Notebook) for how to access and use the data.

# Hardware
There are a wide variety of lidar sensors available.  Our group tends to focus on smaller, inexpensive mobile units like:
* [Ouster](https://ouster.com/) [[workshop](https://www.youtube.com/watch?v=1imzEGKwjEw)]
* [Velodyne](https://github.com/thomaspingel/neil/wiki/Velodyne-Lidar)
* [Intel RealSense L515](https://www.intelrealsense.com/lidar-camera-l515/)
* [Blickfeld](https://github.com/thomaspingel/neil/wiki/Blickfeld-Lidar)
* [Livox](https://github.com/thomaspingel/neil/wiki/Livox-Lidar-Scanner)
* https://e38surveysolutions.com/products/resepi-hesai-xt-32-drone-lidar

# This information needs to be sorted!

### Software
* Primary
     * [ArcGIS Pro](https://pro.arcgis.com/en/pro-app/latest/help/data/las-dataset/use-lidar-in-arcgis-pro.htm)
     * [CloudCompare](https://www.danielgm.net/cc/)
     * [lastools](https://rapidlasso.com/lastools/)
     * [neilpy](https://github.com/thomaspingel/neilpy)
     * [PDAL](https://pdal.io/)
     * [Potree](https://potree.github.io/) 
* Other
     * [Telesculptor](http://telesculptor.org/)
     * R packages such as lidR and rlas


* Background
	* Briese. 2010. Extraction of Digital Terrain Models. [[archive](https://drive.google.com/file/d/1liqB6WZWCc7c8IxCUm6wMw8A8uACdr0s/view?usp=sharing)].
	* CloudCompare. [Cloth Simulation Filter](https://www.cloudcompare.org/doc/wiki/index.php?title=CSF_(plugin)).
	* [Lidar360](https://greenvalleyintl.com/software/lidar360/)
	* [PointNet++](https://github.com/charlesq34/pointnet2)
* Data
    * Blacksburg Area Sample Tile: [USGS_LPC_VA_FEMA-NRCS_SouthCentral_2017_D17_17SNB52002200.laz](ftp://rockyftp.cr.usgs.gov/vdelivery/Datasets/Staged/Elevation/LPC/Projects/VA_FEMA-NRCS_SouthCentral_2017_D17/VA_South_Central_B1_2017/LAZ/USGS_LPC_VA_FEMA-NRCS_SouthCentral_2017_D17_17SNB52002200.laz) [[archive](https://drive.google.com/file/d/1a3FvIMuVns3sp0hQ3lDkkXYEWxww4Bbm/view?usp=sharing)]
	* [NOAA's Interagency Elevation Inventory](https://coast.noaa.gov/inventory/), [Data Access Viewer](https://coast.noaa.gov/dataviewer/#/) and [zipfile of data sources](https://www.fisheries.noaa.gov/inport/item/64219) and [ArcGIS Pro importable document](https://maps.coast.noaa.gov/arcgis/rest/services/USInteragencyElevationInventory/USInteragencyElevInventory/MapServer).
	* [OpenTopography](https://opentopography.org/).
	* [USGS 3DEP Program](https://www.usgs.gov/core-science-systems/ngp/3dep).
	* [VGIN Lidar Data Download](https://vgin.maps.arcgis.com/apps/Viewer/index.html?appid=1e964be36b454a12a69a3ad0bc1473ce).
        * [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/3dep-lidar-copc#Example-Notebook)

### State Lidar Portals
|   |   |   |   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|---|---|
|    |    |    |    |    |    |    |    |    |    | ME |
|    |    |    |    | MN |    |    |    |    | VT | NH |
| [WA](https://lidarportal.dnr.wa.gov/) | ID | [MT](https://www.msl.mt.gov/geoinfo/msdi/elevation/usgs-3dep) | ND | WI | IL | MI |    | [NY](https://orthos.dhses.ny.gov) | MA |    |
| OR | NV | WY | SD | [IA](https://geodata.iowa.gov/pages/lidar) | IN | OH | PA | NJ | CT | RI |
| CA | UT | CO | NE | MO | KY | WV | [VA](https://www.arcgis.com/home/item.html?id=1e964be36b454a12a69a3ad0bc1473ce) | MD | DE |    |
|    | AZ | NM | KS | AR | TN | NC | SC |    |    |    |
|    |    |    | OK | LA | MS | AL | GA |    |    |    |
| HI | AK |    | TX |    |    |    |    | FL |    |    |

### Mobile lidar units
* https://www.geosunlidar.com/sale-13559422-short-range-130m-detection-0-96km2-dji-drone-lidar.html
* https://www.foxtechfpv.com/foxtech-slam100-handheld-laser-scanner.html

# Ice-Sat 2
* https://www.youtube.com/watch?v=Dj_5QDVaOEI
* https://openaltimetry.org/data/icesat2/
* https://observer.globe.gov/news-events-and-people/news/-/obsnewsdetail/19589576/tree-height-clouds-and-icesat-2-an-example-of-the-importance-of-taking-multiple-observations-at-the-same-time-and-same-place

# Popular Press Articles
* [This North Carolina boulder carved a satisfying track as it slid downhill, and you can see it with lidar imagery](https://blogs.agu.org/thefield/2022/07/29/this-north-carolina-boulder-carved-a-satisfying-track-as-it-slid-downhill-and-you-can-see-it-with-lidar-imagery/)
* [How to clear mines using UAV LiDAR](https://www.geoconnexion.com/publication-articles/how-to-clear-mines-using-uav-lidar)

# FAQ
* How many ground points does it take to make a DTM?
     * 2 per grid cell. [1](https://groups.google.com/g/lastools/c/cZromVXHMyY?pli=1), [2](https://www.usgs.gov/3d-elevation-program/topographic-data-quality-levels-qls)
* How do you make a profile and download LAS data in Potree
    * https://youtu.be/bqLN3AHD-js

# References
* Sithole and Vosselman. 2004. [Experimental Comparison of Filter Algorithms for Bare-Earth Extraction from Airborne Laser Scanning Point Clouds](https://doi.org/10.1016/j.isprsjprs.2004.05.004). [[archive](https://drive.google.com/file/d/1DA56uM7HS9MUWNeDbOjG9khuBd0JA1bX/view?usp=sharing)]
* Meng et al. 2010. [Ground Filtering Algorithms for Airborne LiDAR Data - A Review of Critical Issues](https://doi.org/10.3390/rs2030833). [[archive](https://drive.google.com/file/d/140o8BgyI7E2azD7d73M5hXL8c7-BmSI0/view?usp=sharing)]
* Pingel et al. 2013. [An Improved Simple Morphological Filter for the Terrain Classification of Airborne LiDAR Data](10.1016/j.isprsjprs.2012.12.002). [[archive](https://drive.google.com/file/d/1x_Ap8tmIrwJtpYPbIV4Qw0SxauZb6FQW/view?usp=sharing)]
* Abdeldayem. 2019. [Automatic Weighted Splines Filter (AWSF): A New Algorithm for Extracting Terrain Measurements From Raw LiDAR Point Clouds](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=8905782).
* Axelsson. 1999. [Processing of Laser Scanner Data - Algorithms and Applications](https://doi.org/10.1016/S0924-2716(99)00008-8).
* Axelsson. 2000. [DEM Generation from Laser Scanner Data Using Adaptive TIN Models](https://www.isprs.org/proceedings/XXXIII/congress/part4/111_XXXIII-part4.pdf).
* Butler et al. 2021. [PDAL: An open source library for the processing and analysis of point clouds](https://doi.org/10.1016/j.cageo.2020.104680).
* Casana et al. 2021. [Exploring archaeological landscapes using drone-acquired lidar: Case studies from Hawai’i, Colorado, and New Hampshire, USA](https://doi.org/10.1016/j.jasrep.2021.103133).
* Ćmielewski et al. 2021. [UAV LiDAR Mapping in the Historic Sanctuary of Machupicchu: Challenges and Preliminary Results: Part 1](https://doi.org/10.48234/WK67LIDAR). [[archive](https://yadda.icm.edu.pl/yadda/element/bwmeta1.element.baztech-854b93cd-8962-4f82-a6f7-b4bca449dc5f/c/CmielowskiB_LidarMapping.pdf)]
* Jin et al. 2020. [A point-based fully CNN for airborne lidar ground point filtering in forested environments](https://doi.org/10.1109/JSTARS.2020.3008477). [[data](http://www.3decology.org/benchmark-dataset-for-airborne-lidar-system-filtering-in-forested-environments)]
* Krishnan et al. 2011. [OpenTopography: a services oriented architecture for community access to LIDAR topography](https://doi.org/10.1145/1999320.1999327).
* Kreylos et al. 2008. Immersive Visualization and Analysis of LiDAR Data. [[Academia.edu](https://www.academia.edu/download/52366906/978-3-540-89639-5_8120170329-1480-1vsn11p.pdf)]
* Ozcan et al. 2018. [Ground filtering and DTM generation from DSM data using probabilistic voting and segmentation](https://doi.org/10.1080/01431161.2018.1434327).
* Prathap et al. 2019. [Ground and Non-Ground Separation Filter for UAV Lidar Point Cloud](https://arxiv.org/pdf/1911.06994.pdf).
* Song et al. 2022. [2D&3DHNet for 3D Object Classification in LiDAR Point Cloud](https://doi.org/10.3390/rs14133146).
* Yilmaz. 2021. [Automated ground filtering of LiDAR and UAS point clouds with metaheuristics](https://doi.org/10.1016/j.optlastec.2020.106890).
* Zhang et al. 2016. [An easy-to-use airborne lidar filtering method based on cloth simulation](https://doi.org/10.3390/rs8060501).
* Zhao et al. 2016. [Improved progressive TIN densification filtering algorithm for airborne LiDAR data in forested areas](https://doi.org/10.1016/j.isprsjprs.2016.03.016).