Structure from Motion (SfM) is the process of taking sequential images, usually captured from an aircraft or drone, and using a comparison of keypoints within images to digitally reconstruct the environment in 3D.  Inputs to this process are generally georeferenced images, and outputs are generally point clouds, orthophotos and DEMs/DTMs/DSMs.  The technique has its basis in stereo-photogrammetry in which paired photographs were used to measure the environment and create topographic maps.  Sometimes multiple cameras are still used, but the motion of the camera essentially replicates the multiple views and so single cameras are often used to simplify the process and/or reduce carrying weight the drone.  The same technique can be applied to thermal imaging and to photographs taken terrestrially. 

A recent project, [openaerialmap.org](https://map.openaerialmap.org), allows users to publish the orthoimagery they develop.

Note: Open Photogrammetry Format (OPF) and Pix4D to NERF (pyopf)

### Background Information
* As an overview, you may want to watch [this lecture by Dr. Pingel from the Geovisualization class](https://www.youtube.com/watch?v=aojA9YWIJgE) on photogrammetry and structure from motion.  Slides are here: [[pptx](https://drive.google.com/u/0/uc?id=1UAm-xiWTKP9iwXaMZDBsBy2FY_gG0sf8&export=download) [pdf](https://drive.google.com/file/d/1txK-lAiS5kS0YH3IK49b2-wt9ARQFPX1/view?usp=sharing)]
* [Here](https://info.vercator.com/blog/reality-capture-101-point-clouds-photogrammetry-and-lidar) is a quick refresher on LiDAR, photogrammetry, and how they relate.  
* Two good academic articles to get started are this one by [Westoby et al. (2012)](https://doi.org/10.1016/j.geomorph.2012.08.021) and this one by [Elnter et al. (2016)](https://doi.org/10.5194/esurf-4-359-2016).

### Software Overview
* We generally use Pix4Dmapper for most of our processing.  Pix4D has other products, including Pix4Dcloud, Pix4Dcapture for drone flight planning, and Pix4Dcatch for smartphone/tablet capture.
* Microsoft ICE (now mostly discontinued) is good for very quick image stitching, but the results are not 3D models or orthophotos - just mosaics.
* We're exploring the use of [RealityCapture](https://www.capturingreality.com/) and [nFrames SURE](https://www.nframes.com/) for merging SfM with lidar.  Lots of people use Agisoft Metashape, which has a [30-day free trial](https://www.agisoft.com/downloads/installer/) and [some tutorial videos](https://www.youtube.com/channel/UCPheXwPeFLnWHo8u4ksSH7w/playlists).
* [A full list of software is below](https://github.com/thomaspingel/neil/wiki/Photogrammetry-and-Structure-from-Motion-(SfM)#sfm-software).

### Getting Started with Microsoft ICE
* Although now discontinued, Microsoft's Image Composite Editor is a great way to learn the process of fusing multiple images together.  ICE is part of a large suite of Microsoft computer vision and image processing tools.  In fact, one of the oldest SfM applications was Microsoft's [Photosynth](https://www.ted.com/talks/blaise_aguera_y_arcas_how_photosynth_can_connect_the_world_s_images), based on [Noah Snavely's Bundler](https://www.cs.cornell.edu/~snavely/bundler/). The results aren't orthophotos and there is no 3D structure, but it's still a good way to get used to the process of fusing images together.  As a bonus, you get you see how projections can be used to modify the results.  What fun!
* The old ICE download page is [here](https://www.microsoft.com/en-us/research/product/computational-photography-applications/image-composite-editor), but we have an archived copy [here](https://drive.google.com/file/d/1gDVMARaBidcX0HrSyWwWFFg-nbwZYvdt/view?usp=sharing).  To use ICE, it's as simple as dragging multiple images into the software.  Most of the defaults can simply be accepted.  Use your own images to assemble, or try with one of the sample SfM datasets listed below. Video tutorials: [youtu.be/YvaqgKvKTGk](https://bit.ly/3gqWDBh) and [youtu.be/_aK-Xue9bg4](https://bit.ly/3dnVuIJ), [Sample ICE reconstruction of drone flight](https://drive.google.com/open?id=1DcrsGEAGPJgJC4BpcaKnuIHwJUUK37_O)
### Getting Started with ESRI products
[Esri's Reality line of products] is built on other tools like Pix4D (Drone2Map) and nFrames SURE (Reality Studio).  Here are some resources:
* [Community projects](https://community.esri.com/t5/arcgis-reality/ct-p/arcgis-reality)
* [ArcGIS Reality Studio](https://www.esri.com/en-us/arcgis/products/arcgis-reality/products/arcgis-reality-studio) and [help](https://doc.arcgis.com/en/reality-studio/latest/help/what-is-reality-studio.htm)
* [ArcGIS Reality for ArcGIS Pro](https://www.esri.com/en-us/arcgis/products/arcgis-reality/products/arcgis-reality-for-arcgis-pro) and [help](https://pro.arcgis.com/en/pro-app/latest/help/data/imagery/introduction-to-arcgis-reality-extension.htm)
* [Aerial Mapping Resources](https://www.esri.com/en-us/arcgis/products/arcgis-reality/resources)

### Getting Started with RealityCapture
* NEIL has an academic license for [RealityCapture](https://www.capturingreality.com/).  Use these [tutorials to get started](https://www.capturingreality.com/RealityCapture-Tutorials).  RC was recently purchased by Epic Games and is oriented primarily toward model generation, but has a number of excellent features including the incorporation / fusion of lidar data with photogrammetry.  Goose has a copy of RC that is installed and licensed.

### Getting Started with WebODM
* Virginia Tech has an instance of [WebODM](https://www.opendronemap.org/) running that allows you to process SfM imagery through a web interface on a remote machine.  It's a great way to get started!  Sign up for access [here](https://4help.vt.edu/sp?id=sc_cat_item&sys_id=39a194c7db5688101420581848961941), and then begin accessing the service at [uavmapping.gis.vt.edu](https://uavmapping.gis.vt.edu).  Dr. Pingel has prepared a [tutorial on using WebODM at VT](https://youtu.be/ISNgHnbBHtk).

### Getting Started with Pix4D
* We generally use [Pix4D](https://www.pix4d.com/) in the lab for reconstructions.  Other popular options are [Agisoft](https://www.agisoft.com/) and [OpenDroneMap](https://www.opendronemap.org/).  We've recently begun experimenting with [RealityCapture](https://www.capturingreality.com/) and nFrames' [SURE](https://www.nframes.com/), both of which will additionally fuse photogrammetry with lidar.  A complete list of software is given below.
* Pix4D is available for [download as a trial](https://support.pix4d.com/hc/en-us/articles/202557299-Software-Download-and-Installation), but is also installed on all lab machines and in the Wallace 101 lab.  Since Pix4D is a [resource-intensive application](https://support.pix4d.com/hc/en-us/articles/115003928846-Hardware-case-study), you'll generally want to have a good multi-core processor, at least 32 GB of RAM, and an Nvidia graphics card. The trial is fully featured and lasts for two weeks.  Otherwise, you'll need a Pix4D account.  CNRE hosts a license (to which NEIL contributes), and has a login and password, but this can't be shared with students directly for security reasons.
* Pix4D has a number of [excellent sample datasets](https://support.pix4d.com/hc/en-us/articles/360000235126-Example-projects-real-photogrammetry-data) and tutorials for getting started available on YouTube.  [This playlist for learning Pix4D Desktop is a good place to start](https://youtube.com/playlist?list=PL8ZbncaV3f_anQs_DoyKUxmNDApxM0HT8).
* As a first project, use Pix4D to make a reconstruction of a sample dataset like the [quarry](https://drive.google.com/file/d/1CukEaP98Ffv9zo2cmrosG0t-D0ADxRK3/view?usp=sharing) or [a house outside of Blacksburg](https://drive.google.com/file/d/18rz1KrGvHo-Flht7bgjHPFzQVJpXg9LB/view?usp=sharing). Open and visualize the point cloud in CloudCompare, the mesh in one of the Windows 3D viewers, and the orthophoto in ArcGIS. Watch these video tutorials to help you along: [[Part 1](https://www.youtube.com/watch?v=uwJp8ki4ZtM)] [[Part 2](https://youtu.be/e9MdFc8KwWY)] [[Part 3](https://youtu.be/2LE40eA-AVo)]. 

### Sample Datasets
| Dataset | # | Size | Vehicle | Description |
| ------- | - | ---- | ------- | ----------- |
| [Pix4D Quarry](https://drive.google.com/file/d/1QqWcg7ku7ZWLh7omzIKvE4ts3dPco3CU/view?usp=sharing) | 127 | 0.5 GB | Pix4D | A sample dataset provided by Pix4D for demonstrations and benchmarking. |
| [Bishop House 1](https://drive.google.com/file/d/1Q8x-kDUGueh_3k_4FZa4IBt23xCkzA1f/view?usp=sharing) | 172 | 2.2 GB | Mavic 2 | A double-grid mission at property near Blacksburg, VA. |
| [Bishop House 2](https://drive.google.com/file/d/1QF0chbeLDPSEZ_W5UTNZf0k1O3KDbSf7/view?usp=sharing) | 430 | 1.0 GB | Iris+ / GoPro 4 | A double-grid mission flown at a property near Blacksburg, VA.
| [Capers Island](https://drive.google.com/file/d/1QQe7mUzs5KHoqBFfI58iGDsVibw4bEMr/view?usp=sharing) | 179 | 0.9 GB | Mavic 2 | A single-grid flight over a beach in South Carolina |
| [Franklin County Tornado](https://drive.google.com/file/d/1QbkeDh0PydK9za9xK-Hs42lHQUuRoVzh/view?usp=sharing) | 123 | 1.2 GB | Mavic 2 | A small section of tornado damage from the Franklin County Tornado (April 2019) |
| [NIU](https://drive.google.com/file/d/1Qf8Ey_POPJ2lZFTUGBtITEZ5xprm5jPr/view?usp=sharing) | 293 | 0.5 GB | Iris+ / GoPro 4 | A small section of the NIU campus, flown with the Iris+ and GoPro Hero 4 | 116 | 
| [Old Middle School Tree](https://drive.google.com/file/d/1Qr_Ue82iplE3jCFpD1hLliUFvtkvjvSg/view?usp=sharing) | 116 | 2.0 GB | Mavic 2 | A detailed scan of an oak tree at the old Blacksburg Middle School |
| [VT - Major Williams](https://drive.google.com/file/d/1QxZyWGeQu2zE4YkZATlu9zqJxynp8MYm/view?usp=sharing) | 298 | 2.2 GB | Mavic 2 | NE section of Virginia Tech Campus near Major Williams Hall |
| [Owens Park Trail](https://drive.google.com/file/d/1QkjoPMxaVoGuWH_kn0bkx-4cc5G8fL0q/view?usp=sharing) | 799 | 1.8 GB | POAS / GoPro 8 | Section of paved walking trail in Owens Park. |
| [Old Johnson](https://drive.google.com/file/d/16jNiolSDuuThWbjCsHy6L4iDdV0HFs8A/view?usp=sharing) | 668 | 3.81 GB | Mavic 3T | Double grid nadir and 8-point obliques of area around Old Johnson at Binghamton University |
| [GoPro 11 Dataset](https://drive.google.com/file/d/1mfqo7HLjRqrMHHL0Wji3N32Q6_EtPYMa/view?usp=sharing) | 111 | 600 MB | GoPro 11 | Single grid nadir |
| [Multispectral Dataset](https://www.webpages.uidaho.edu/vakanski/Multispectral_Images_Dataset.html) | | | Parrot Sequoia | U of Idaho |
 
### Bad Camera Models
* Many Pix4D camera models are bad, and we've compiled a list of corrected models and a calibration procedure [here](https://github.com/thomaspingel/neil/wiki/Camera-Calibration).

### Pix4D Settings
* There really isn't a single group of settings that will work in all cases.  Pix4D has templates for Mapping and Modeling that are often good starts.  You can also create your own.
* We've found that for many application, the **3D Models** template works best for Step 1, but with Geometrically Verified Matching enabled (2nd tab) and Rematching enabled (3rd tab).  An image of these settings [is here](https://github.com/thomaspingel/neil/blob/master/images/pix4d.step1_settings.png).  
* We've found that the **3D Maps** template works best for Step 2, but with exporting a LAZ file instead of LAS (files merged to one), Classify Point Cloud enabled, Image Scale set to Full, 3D Textured Mesh disabled (unless needed).  An image of these settings [is here](https://github.com/thomaspingel/neil/blob/master/images/pix4d.step2_settings.png).
* For Step 3, you may want to specify the resolution, rather than just accepting the default of 1 GSD, especially if your camera is terrestrial (POAS, rover, etc.).
* **However, a deeper understanding of what these settings are, what they do, what they're for, how they affect output, and how they affect processing time will serve you well!**  Ask questions!  Try combinations and note the differences!  Your improved knowledge of these settings will help you process data faster and better than just using even these defaults.
* [This page](https://support.pix4d.com/hc/en-us/articles/360044439272-Densify-PIX4Dmatic) gives a good overview of different settings.  This applies to Pix4Dmatic, which as far as we can tell is mostly just a faster implementation.


### Collective Wisdom
* Good data collection is key to an easy reconstruction.  Plan your mission carefully to collect a double-grid if possible, ideally at more than one height and at different camera angles.  Conventional wisdom suggests that putting the camera at slightly off-nadir (10-20 degrees) is preferable. Sources: [1](https://support.pix4d.com/hc/en-us/articles/202557459-Step-1-Before-Starting-a-Project-1-Designing-the-Image-Acquisition-Plan-a-Selecting-the-Image-Acquisition-Plan-Type), [2](https://dronelife.com/2016/03/31/4-steps-making-3d-model-drone/).  People generally recommend to collect data at around noon to minimize shadows and shadow movement, or under overcast conditions.   
* A good resource when planning collection is the [Drone Mapping Worksheet](https://docs.google.com/spreadsheets/d/1Kzh125hVXvI8DJQuSqGvr_7pEc6wVBKl/edit?usp=sharing&ouid=101980480072324211985&rtpof=true&sd=true) by Nathan Eick, often posted to the [Drone Mapping Group on Facebook](https://www.facebook.com/groups/DroneMappingNation).
* Plan to collect several Ground Control Points (GCPs) over the study area with RTK GPS.  Either place targets, or collect points in the natural environment.  If the latter, manholes generally make readily identifiable features in the air, but any small, high-contrast, **flat** object can work.  Be sure to take careful notes about the position of the GCP to avoid misidentification later.  A photo with a camera phone makes for a good backup.  If placing target or making marks, make sure this is done prior to image collection.
* Make sure camera settings are set for correct exposure, speed, etc. (3DR recommendations for GoPro at [1](https://www.spivo.com/blogs/news-updates/gopro-protune-settings-everything-you-need-to-know-before-you-shoot-with-it) and [2](https://3drpilots.com/threads/suggested-gopro-settings-for-solo.1657))
* Make sure the clock is set precisely before collection.  If using a GoPro, take a photo of a time source (e.g., time.gov, or [time.is/just](https://time.is/clock) and use period to get fractional seconds) with the camera for easy validation of timestamps later.  Triple check the camera is running before launch. When pulling data, copy from the SD card directly rather than from the USB connection.  The new [GoPro Labs GPS Sync](https://gopro.github.io/labs/control/gpssync/) works great for Hero 9 and 10s.
* Collect with RTK GPS if possible.  This should reduce or eliminate the need for GCPs.
* When loading images into Pix4D, it's generally best to have images in EGM 96 altitudes already.  We often use UNAVCO to do the conversion from the WGS84 datum.  It's unclear how well Pix4D handles the vertical datum conversions.  Any attribute can be edited here, and CSV files can be read in to define or replace existing values.  To edit all values, right-click and set all values (sometimes the first attempt doesn't "take").  Horizontal and vertical accuracies are often far too high (5m and 10m default).  These values represent the standard deviation, so are better set to something in the 2-5 m range.  Omega, Phi, and Kappa are not yaw/pitch/roll, but instead include the heading of the craft.  Neilpy has a converter for YPR2OPK, and these values can be inferred from the GPS track if necessary (e.g, if using a GoPro).  Be sure the camera model is set correctly, as this is a *critical* series of parameters.  Wrong values here will cause the reconstruction to fail.  We've seen items in the database with incorrect values.
* We've had best results with model-like settings for Step 1 and map-like settings for Steps 2 and 3 in Pix4D.  
     * **For Step 1**, Keypoints Image Scale can often be set to 1/2 or 1/4 if the scene is well differentiated, but for optimal results Full is recommended for final processing.  Free Flight / Terrestrial generally makes for better results, but takes 5x times longer.  We recommend using Geometrically Verified Matching and Calibration set to Rematch.  Sometimes Internal Parameters can be set to All Prior or None if the camera model is known to be good and reconstruction is problematic.
     * **For Step 2**, you'll generally want to set the Image Scale to Full unless doing exploratory analysis.  Export as LAZ and check Merge Tiles into One File.  Point Density should generally be set to Optimal.  "High" produces **very** dense point clouds, but can take a **very** long time to run (e.g., a week!).  We generally don't produce meshes, and leave the Matching Window Size to 7x7.'
     * **For Step 3**, default settings are generally fine, but if using photogrammetry on a stick, you may want to set the resolution to a fixed value rather than use the defaults, as the default GSD value could be under 1 cm.
     * It's kind to turn resources down a few clicks if you're using a shared computer, or if you want your computer to be responsive during the run.

### Troubleshooting
* **Doming or curvature** in a reconstruction usually happens when the camera model is wrong, and can be addressed by fixing the camera model, adding GCPs or MTPs, and setting the vertical height accuracy to a precise (low) value.  This is a complex issue and we have a [whole wiki page about this](https://github.com/thomaspingel/neil/wiki/SfM-Doming-or-Curvature-Prevention-and-Correction).
* **Ghosting** happens when keypoints break into sets of matching images, with the result being several "versions" of the surface.  We've found this is most easily addressed with the addition of Manual Tie Points (MTPs).  A few MTPs spread out over your project as a "check" is often a good idea, even if you're using RTK GPS. When MTPs are useful, you'll notice that the placement of them is difficult - images are poorly registered, so the "suggested" locations of MTPs in yet-unmarked images is often significantly off.  As the reconstruction improves, the suggested locations should be much closer or even exactly on target.  For this reason, you should chose MTP locations in images where you'll be able to 100% correctly identify them in other images.
[[Video example](https://youtu.be/cglIwXxCydQ)]

### Pix4D Resources
Pix4D has a wide variety of resources to support its use, including a [YouTube Channel](https://www.youtube.com/channel/UCXHBqjCbv1wj_-itfvpVNIA), [excellent documentation](https://support.pix4d.com/hc/en-us/categories/200228639-Desktop), and an [active knowledge base / forum](https://community.pix4d.com/).  Some individual videos and articles we've found useful:
* [Accurate Georeferencing in Pix4D](https://youtu.be/DxiO4DZHtNA)
* [Do more GCPs equal more accurate drone maps?](https://www.pix4d.com/blog/GCP-accuracy-drone-maps).
* [Getting started with your first Pix4DMapper project](https://www.youtube.com/watch?v=ZNKOWP8qAMY).
* [How to Export Pix4D projects for 3D Printing](https://www.youtube.com/watch?v=Fihmlhj1pKQ&ab_channel=WorkshopScience)
* [Improved accuracy for rolling shutter cameras](https://www.pix4d.com/blog/rolling-shutter-correction).
* [Measuring distances, areas, and volumes in 3D](https://youtu.be/utDlWU-xJb0)
* [Planning a flight](https://support.pix4d.com/hc/en-us/articles/202557459-Step-1-Before-Starting-a-Project-1-Designing-the-Image-Acquisition-Plan-a-)
* [Using the Mosaic Editor](https://youtu.be/KUYSy1cIy7s) for tweaking orthophoto output.
* [Webinar on Indoor Mapping](https://www.youtube.com/watch?v=8HuOvf4rKaw).
Selecting-the-Image-Acquisition-Plan-Type)
* https://community.pix4d.com/t/phantom-4-pro-rolling-shutter-effect/3555/15
* https://support.pix4d.com/hc/en-us/articles/360015702911-FAQ-on-the-accurate-geolocation-pipeline
* https://support.pix4d.com/hc/en-us/articles/205327965-Menu-Process-Processing-Options-1-Initial-Processing-Calibration#label2
* [Designing the Image Acquisition Plan](https://support.pix4d.com/hc/en-us/articles/202557459-Step-1-Before-Starting-a-Project-1-Designing-the-Image-Acquisition-Plan-a-Selecting-the-Image-Acquisition-Plan-Type)


### SfM Software
* Historical
     * [Photosynth](https://en.wikipedia.org/wiki/Photosynth) (2006)
* Commercial
     * [Agisoft Metashape / PhotoScan](https://www.agisoft.com/) (2010)
     * [Canvas.io](http://canvas.io/)
     * [Cupix](https://www.cupix.com/)
     * [DroneDeploy](https://www.dronedeploy.com/) (2013)
     * [Embark](https://medium.com/embarkstudios/one-click-photogrammetry-17e24f63f4f4) for turning scans into game-ready meshes
     * ESRI's Drone2Map.  Tutorials [1](https://www.esri.com/videos/watch?videoid=WNITCBiRPM0&title=introduction-learn-the-basics-of-arcgis-drone2map), [2](https://www.youtube.com/watch?v=fvhaLHu0_kU&ab_channel=Franchyze923), and [3](https://www.youtube.com/watch?v=GiXAg_xIbzs&ab_channel=Franchyze923).
     * [nFrames SURE](https://www.nframes.com/) Code: CD6X-TAMV-DUJA-KRV4-I6IQ-KI98-KEXT
     * [NVIDIA's NeRFs](https://developer.nvidia.com/blog/getting-started-with-nvidia-instant-nerfs/)
     * [Pix4D](https://www.pix4d.com/) / [Drone2Map](https://www.esri.com/en-us/arcgis/products/arcgis-drone2map/overview) (2011)
     * [polycam](https://poly.cam) for iPhones
     * [Qimera](https://confluence.qps.nl/qimera/1.0/en/how-to-qimera-structure-from-motion-sfm-182618077.html) - SfM tools for bathymetry
     * [RealityCapture](https://www.capturingreality.com/) (2016)
     * [Sitescape](https://aecmag.com/technology-mainmenu-35/2048-new-reality-capture-app-uses-lidar-sensor-on-ipad-pro)
     * [Uzuverse](https://uzuverse.com/) and [article that describes it](https://techxplore.com/news/2022-12-google-earth-steroids-boost-urban.html).
* Open Source / Computational Toolkits
     * [AliceVision/Meshroom](https://alicevision.org/)
     * [Matlab](https://www.mathworks.com/help/vision/ug/structure-from-motion.html)
     * [OpenCV SfM](https://docs.opencv.org/master/de/d7c/tutorial_table_of_content_sfm.html)
     * [OpenDroneMap (ODM)](https://www.opendronemap.org/): VT has WebODM running on a campus server.  To use, request access [here](https://vt4helptest.service-now.com/sp?id=sc_cat_item&sys_id=39a194c7db5688101420581848961941) and then access the service itself at [uavmapping.gis.vt.edu](https://uavmapping.gis.vt.edu/).
     * [Python VisualSFM](https://gist.github.com/patriciogonzalezvivo/0cc2d0fb6e9af9040eff)
     * [TeleSculptor](https://telesculptor.org/) and [Examples](https://github.com/Kitware/TeleSculptor/tree/master/examples)

### Non-Academic Articles
* https://hackaday.com/2022/10/02/in-a-way-3d-scanning-is-over-a-century-old/
* https://towardsdatascience.com/the-ultimate-guide-to-3d-reconstruction-with-photogrammetry-56155516ddc4
* Video: [The Chips that See: Rise of the Image Sensor](https://www.youtube.com/watch?v=4dX2IsZDBfg)

### References
* Alexiou et al. 2021. [Comparing high accuracy t-lidar and UAV-SfM derived point clouds for geomorphological change detection](https://doi.org/10.3390/ijgi10060367). [[archive](https://drive.google.com/file/d/10yxTGuLdxvuJenbiDPqqjIochsPFbQdV/view?usp=sharing)]
* Alfio et al. 2021. [Influence of Image TIFF Format and JPEG Compression Level in the Accuracy of the 3D Model and Quality of the Orthophoto in
UAV Photogrammetry](https://doi.org/10.3390/jimaging6050030).
* Barba et al. 2019. [Accuracy Assessment of 3D Photogrammetric Models from an Unmanned Aerial Vehicle](https://doi.org/10.3390/drones3040079).
* Bianco et al. 2018. [Evaluating the performance of Structure from Motion pipelines](http://dx.doi.org/10.3390/jimaging4080098). [[archive](https://drive.google.com/file/d/1KGXoGz5Zgk7pJgzhIrPmqb0GsV0PMOlL/view?usp=sharing)]
* Burdziakowski and Bobkowska. 2021. [UAV photogrammetry under poor lighting conditions - accuracy considerations](https://doi.org/10.3390/s21103531).
* Brunier et al. 2016. [Close range airborne SfM for high-resolution morphometric surveys - examples from an embayed rotating beach](https://doi.org/10.1016/j.geomorph.2016.02.025).
* Cabo et al. 2021. [Influence of the Number and Spatial Distribution of Ground Control Points in the Accuracy of UAV-SfM DEMs: An Approach Based on Generalized Additive Models](https://doi.org/10.1109/TGRS.2021.3050693).
* Perez-Alvarez et al. 2019. [A protocol for mapping archaeological sites through aerial 4k videos](https://doi.org/10.1016/j.daach.2019.e00101.). [[Academia.edu](https://www.academia.edu/39010242/A_protocol_for_mapping_archaeological_sites_through_aerial_4k_videos?email_work_card=title)]
* Chirico et al. 2020. [Evaluating Elevation Change Thresholds between Structure-from-Motion DEMs Derived from Historical Aerial Photos and 3DEP LiDAR Data](https://doi.org/10.3390/rs12101625).
* **Eltner et al. 2016**. [Image-based surface reconstruction in geomorphometry – merits, limits and developments](https://doi.org/10.5194/esurf-4-359-2016). [[archive](https://drive.google.com/file/d/1VREAKhqrwbjsxD13_d6ZCL0r64RDGrcq/view?usp=sharing)]
* Fernandez. 2018. Monitoring snow depth change across a range of landscapes with ephemeral snowpacks using SfM.
* Flener et al. 2013. Seamless mapping of river channels at high resolution using mobile lidar and UAV-photography.
* Fonstad et al. 2013. [Topographic structure from motion - a new development in photogrammetric measurement](https://drive.google.com/open?id=1HEgXfkwLtDUHyZ-bKSE8qV9TAE6Tx6zD).
* Holata et al. 2018. [Integration of Low-Resolution ALS and Ground-Based SfM Photogrammetry Data. A Cost-Effective Approach Providing an ‘Enhanced 3D Model’ of the Hound Tor Archaeological Landscapes (Dartmoor, South-West England)](https://doi.org/10.3390/rs10091357).
* Iheaturu et al. 2020. [An Assessment of the accuracy of Structure-from-Motion (SfM) Photogrammetry for 3D terrain mapping](http://dx.doi.org/10.15576/GLL/2020.2.65). [[academia.edu](An Assessment of the accuracy of Structure-from-Motion (SfM) Photogrammetry for 3D terrain mapping)]
* Isibue and Pingel. 2020. [Unmanned aerial vehicle based measurement of urban forests](https://doi.org/10.1016/j.ufug.2019.126574).
* **James and Robson. 2014**. [Mitigating systematic error in topographic models derived from UAV and ground‐based image networks](https://doi.org/10.1002/esp.3609). [[archive](https://drive.google.com/file/d/1Xa8xG2HRikoE0Qe-R-ujGyYkDLGF0GVx/view?usp=sharing)]
* James et al. 2020. [Mitigating systematic error in topographic models for geomorphic change detection: accuracy, precision and considerations beyond off‐nadir imagery](https://onlinelibrary.wiley.com/doi/full/10.1002/esp.4878).	
* Lovitt, Rahmann, and McDermid. 2017. Assessing the value of UAV photogrammetry for characterizing terrain in complex peatlands.
* Lucieer, de Jong, and Turner. 2013. Mapping landslide displacements using SfM.
* Luetzenburg et a. 2021. [Evaluation of the Apple iPhone 12 Pro LiDAR for an Application in Geosciences](https://doi.org/10.1038/s41598-021-01763-9).
* Mancini et al. 2013. Using UAV for high-resolution reconstruction of topography.
* Manfreda et al. 2019. [Assessing the Accuracy of Digital Surface Models Derived from Optical Imagery Acquired with Unmanned Aerial Systems](https://doi.org/10.3390/drones3010015).
* Meyer and Skiles. 2019. Assessing the ability of structure from motion to map high resolution snow surface elevations in complex terrain.
* Meyer et al. 2021. [Mapping snow depth and volume at the alpine watershed scale from aerial imagery using Structure from Motion](https://tc.copernicus.org/preprints/tc-2021-34/tc-2021-34.pdf).
* Mohamad et al. 2019. [Evaluating Water Level Changes at Different Tidal Phases Using UAV Photogrammetry and GNSS Vertical Data](https://doi.org/10.3390/s19173778).
* Nel. 2015. [Post-processing of UAV-captured images for enhanced mapping by image stitching](https://doi.org/10.1109/ICCE-Berlin.2015.7391322). [[archive](https://drive.google.com/file/d/1DYB-CX4CTXsCSBC5h_alYw-At9DgFKwX/view?usp=sharing)]
* Obanawa and Sakanoue. 2021. [Conditions of Aerial Photography to Reduce Doming Effect](https://doi.org/10.1109/IGARSS39084.2020.9324666).
* Pingel et al. 2021. [Deriving Land and Water Surface Elevations in the Northeastern Yucatán Peninsula Using PPK GPS and UAV-Based Structure from Motion](https://doi.org/10.1080/23754931.2021.1871937).
* Prior et al. 2022. [Estimation of mean dominant height using NAIP digital aerial photogrammetry and lidar over mixed deciduous forest in the southeastern USA](https://doi.org/10.1016/j.jag.2022.102813).
* Tan et al. 2017. [Automatic Camera Calibration Using Active Displays of a Virtual Pattern](https://dx.doi.org/10.3390%2Fs17040685).
* Vautherin et al. 2016. [Photogrammetric accuracy and modeling of rolling shutter cameras](https://www.researchgate.net/profile/Christoph-Strecha/publication/307530935_PHOTOGRAMMETRIC_ACCURACY_AND_MODELING_OF_ROLLING_SHUTTER_CAMERAS/links/5c8bd57c299bf14e7e7e531b/PHOTOGRAMMETRIC-ACCURACY-AND-MODELING-OF-ROLLING-SHUTTER-CAMERAS.pdf).
* Watson. 2012. [An Automated Technique for Generating Georectified Mosaicsfrom Ultra-High Resolution Unmanned Aerial Vehicle (UAV) Imagery, Based on Structure from Motion (SfM) Point Clouds])(http://doi.org/10.3390/rs4051392).
* **Westoby et al. 2012. [Structure-from-Motion photogrammetry: A low-cost, effective tool for geoscience applications](https://doi.org/10.1016/j.geomorph.2012.08.021). [[archive](https://drive.google.com/file/d/1aAAipVnTYMvrtaoN8sI7N5fsHj7DjRI0/view?usp=sharing)]**
* Wang and Watanabe. 2019. [Impact of Recreational Activities on an Unmanaged Alpine Campsite: The Case of Kuro-Dake Campsite, Daisetsuzan National Park, Japan](https://doi.org/10.3390/environments6030034).
* Xie et al. 2022. [Optimal Self-Calibration Strategies in the Combined Bundle Adjustment of Aerial–Terrestrial Integrated Images](https://doi.org/10.3390/rs14091969).
* Zaksek et al. 2015. [Cloud Photogrammetry from Space](http://dx.doi.org/10.5194/isprsarchives-XL-7-W3-247-2015).
* Zhang et al. 2000. [A flexible new technique for camera calibration](https://ieeexplore.ieee.org/document/888718).