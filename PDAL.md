[PDAL](https://pdal.io/) is the Point Data Abstraction Library, a companion to [GDAL](https://gdal.org/index.html) and [MDAL](https://www.mdal.xyz/).  It is capable of processing point cloud data such as that derived from [lidar](https://github.com/thomaspingel/neil/wiki/Lidar) or [Structure from Motion (SfM)](https://github.com/thomaspingel/neil/wiki/Photogrammetry-and-Structure-from-Motion-(SfM)) in a manner similar to [lastools](https://github.com/thomaspingel/neil/wiki/LAStools).  PDAL can be run on the command line or can be accessed with the python-pdal package.  It is included in the lab's [lidar processing Anaconda environment](https://github.com/thomaspingel/neil/wiki/Python#the-lidar-processing-environment).

# Getting Started
1. Watch [Pingel's introduction to PDAL](https://video.vt.edu/media/Pingel+Zoom+Classroom/1_9zgaj0oy?st=7260) from Advanced Remote Sensing from his Advanced Remote Sensing (NR 6014) course.
2. Install the lab's [lidar processing Python environment](https://github.com/thomaspingel/neil/wiki/Python#the-lidar-processing-environment) that includes pdal.  To activate, open an Anaconda command prompt and
~~~
activate lidar
~~~
3. Follow the [quickstart guide](https://pdal.io/quickstart.html) to see how to use pdal from the command line.  An example to do a ground classification [using some settings for SMRF](https://pdal.io/stages/filters.smrf.html) is:
~~~
pdal ground -i input.las -o output.las --slope .2 --max_window_size 5 --cell_size 1
~~~
4. For more flexibility with inputs and outputs, use **pdal translate**.  This allows you to specify a json file with a set of filters, but lets you specify the inputs and outputs.  For instance, you might develop a classification pipeline like [this one](https://github.com/thomaspingel/pdal_recipies/blob/main/classifier.json), and invoke it like so:
~~~
pdal translate -i input.laz -o classified.laz --json classifier.json
~~~
5. Like translate, [pdal pipeline](https://pdal.io/tutorial/ground-filters.html) will follow a "script" written in a json file, describing a flow of input, processing, and output, including all settings.  The json file acts to document the methodology.  [An example to create a DTM](https://pdal.io/en/latest/workshop/exercises/analysis/dtm/dtm.html), where settings are specified in a json file is:
~~~
pdal pipeline dtm.json
~~~
6. You can also write code to use PDAL to bring data in and out of Python.  See [this notebook for examples of syntax](https://github.com/thomaspingel/pdal_recipies/blob/main/Reading%20Data%20With%20PDAL.ipynb) or the more complete [pdal_recipes](https://github.com/thomaspingel/pdal_recipies).

# Examples
#### Remove / crop out all points from a cloud above 750 meters.
~~~
pdal translate -i input.las -o cropped.las -f filters.crop --filters.crop.where="Z>750"
~~~

#### Read data into a dataframe using PDAL and Python
~~~
fn_in = 'data/USGS_LPC_VA_FEMA-NRCS_SouthCentral_2017_D17_17SNB23501450.laz'
pipeline = pdal.Reader(fn_in).pipeline()
pipeline.execute()
arr = pipeline.arrays[0]
~~~

# Tutorials
* [Pingel's introduction to PDAL](https://video.vt.edu/media/Pingel+Zoom+Classroom/1_9zgaj0oy?st=7260) from Advanced Remote Sensing
* [PDAL installation, pipelines and a bare earth model](https://www.youtube.com/watch?v=QI4zqmaEbc4)

# References
* Butler et al. 2021. [PDAL: An open source library for the processing and analysis of point clouds](https://doi.org/10.1016/j.cageo.2020.104680).