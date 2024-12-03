Both [Google Earth Engine (GEE)](https://github.com/thomaspingel/neil/wiki/Google-Earth-Engine-(GEE)) and [Microsoft's Planetary Computer](https://planetarycomputer.microsoft.com/) are two ways to process very large sets of geospatial data on the web. Microsoft's Planetary Computer is newer, supports Python, and includes 3DEP lidar datasets for processing.  For getting up to speed, listen to the [Mapscaping Podcast on the Planetary Computer](https://mapscaping.com/podcast/the-planetary-computer/).

The MPC is a new tool, still under testing.  However, you can [browse the catalog](https://planetarycomputer.microsoft.com/catalog) and [look at many examples](https://github.com/microsoft/PlanetaryComputerExamples) to get a sense of what can be done.  Much can be done without special permissions, but to use the full capability, you should [request access](https://planetarycomputer.microsoft.com/account/request).

Microsoft Planetary Computer Hubs were taken down in summer 2024, [but it looks like Esri has a replacement](https://www.esri.com/arcgis-blog/products/arcgis-pro/imagery/looking-for-an-alternative-to-the-microsoft-planetary-computer-hub-2/).

* The easiest way to get started with MPC is to install and activate NEIL's [Lidar Python Environment](https://github.com/thomaspingel/neil/wiki/Python#anaconda-lidar-environment), and then add the following two packages:
~~~
pip install pystac_client
pip install planetary_computer
~~~
* [This tutorial on using the Cloud Optimized Point Cloud format with the Planetary Computer](https://planetarycomputer.microsoft.com/dataset/3dep-lidar-copc#Example-Notebook) is a great place to start.

