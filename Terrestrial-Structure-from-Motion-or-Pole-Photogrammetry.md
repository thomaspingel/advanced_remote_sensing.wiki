Terrestrial photogrammetry is a powerful tool to image small locations at sub-centimeter resolutions.  A variety of apps are available for scanning.  Mounting a camera (smartphone, GoPro or similar) to a pole allows the camera to be held several meters above the ground and can improve results, as does the use of a gimbal.  With the use of a dedicated camera such as a GoPro, regular off-the-shelf SfM techniques can be used for reconstruction (often with much better results), though somewhat more expertise is needed than with a typical ~100m drone scan.

Dr. Pingel's lecture from Advanced Remote Sensing on Terrestrial and Pole Photogrammetry is [here](https://youtu.be/lX7W9WE9eY8).

<img src="https://github.com/user-attachments/assets/6e9cbd7c-1111-4560-9e5b-6f1fdd9e32a1" height="500">
<BR clear="all">
NEIL Alumna Johanna Arredondo using pole photogrammetry to collect trail data in Joshua Tree National Park.


# Scanning Apps
[Polycam](https://80.lv/articles/polycam-releases-an-updated-version-of-its-lidar-powered-scanning-app/), [Sitescape](https://www.sitescape.ai/), [RoomPlan](https://www.roadtovr.com/apple-roomplan-ar-mapping), [Scaniverse](https://scaniverse.com/), [3DScanner](https://apps.apple.com/us/app/3d-scanner-app/id1419913995) and [RealityScan](https://www.capturingreality.com/introducing-realityscan) are 3D scanning apps for Android, iPhone or both.  In the past, SiteScape has been most highly rated in our lab, although we're currently evaluating these for quality.  Newer NeRF-based approaches like [lumalabs.ai](https://lumalabs.ai/) have a similar collection type and use SfM for partial reconstruction.  At one time, all of these were free although it's unclear what the current state is.  Most of these are best used to capture relatively small features (tens of meters).  

Starting with the iPhone 12 Pro and iPad of that year, a small, 64x64 lidar array was included. This has provided a number of opportunities for Indoor Mapping and Structure from Motion reconstruction. In general, it seems that the "heavy lifting" of reconstruction is done through SfM, with the lidar providing context. [Rami Tamimi showed that use of a gimbal](https://www.youtube.com/watch?v=faYZdcYsVUU) improves reconstruction over large areas.

Pix4Dcatch ([Android](https://play.google.com/store/apps/details?id=com.pix4dcatch&hl=en_US), [iPhone](https://apps.apple.com/us/app/pix4dcatch-3d-scanner/id1511483044), and [Pix4Dcatch 2.0](https://www.pix4d.com/blog/PIX4Dcatch-2-0/)) is similar, but has the added benefit of not only being able to process data in the cloud, but of downloading full featured models, and even exporting models to run locally on Pix4DMatic.

## Academic References
* Luetzenburg et al. 2021. [Evaluation of the Apple iPhone 12 Pro LiDAR for an Application in Geosciences](https://www.nature.com/articles/s41598-021-01763-9.pdf).

# Pole Photogrammetry
Pole photogrammetry, a specialized technique of Structure from Motion (SfM), involves capturing images from an elevated camera mounted on a pole to create 3D models of objects or landscapes. By positioning the camera at different angles and heights, the method allows for more comprehensive coverage of hard-to-reach areas, such as roofs or archaeological sites. Using SfM algorithms, these multiple overlapping images are processed to reconstruct a detailed 3D model by identifying common points between them and calculating their spatial relationships. This approach offers an efficient and accessible way to conduct surveys in situations where drones or scaffolding might not be practical.

AKA: Photogrammetry on a Stick, Near-Surface Photogrammetry, Terrestrial Structure from Motion, ULAPh (Ultra Low Altitude Photogrammetry), PAP (Pole Aerial Photography)

## Sample Datasets
* A second set collected by Advanced Remote Sensing students is [here](https://drive.google.com/file/d/1nYzKz94Rw9IohTfLwcb1Pjm88uq0EhrR/view?usp=sharing), along with a [walkthrough for processing in PIX4Dmapper](https://youtu.be/bmukBQf0vXw).  Be sure to use the camera model shown [here](https://github.com/thomaspingel/advanced_remote_sensing/blob/main/hero_11.png).
* A sample dataset for Owens Park in Blacksburg, VA is [here](https://drive.google.com/file/d/1QkjoPMxaVoGuWH_kn0bkx-4cc5G8fL0q/view?usp=sharing).


## Collection Protocol
* Make sure camera batteries are fully charged and the date and time on the camera are set.  Make sure the SD card is inserted and has enough space for your project.
* Camera settings should use Time Lapse on a 0.5 second timer.  Capture in the "Wide" setting, with other settings set to "Auto".  You may need to adjust the exposure setting to compensate for a very dark or very light scene.  Be sure to test this with a few sample images that you inspect before collecting all your data.
* Position the camera such that when taking photos (and taking into account that you may be putting the pole in front of you, thus affecting the angle) that the angle is tilted down far enough to avoid the horizon, and up enough to avoid capturing your feet.  Given the choice, it's better to avoid the horizon than your feet.  The longer the pole and the more you hold the pole forward rather than straight up and down, the easier this will be.  The GoPro's vertical field of view is approximately 90 degrees, so a 45 degree angle is a good start.  Take some test photos and inspect the results.  Having horizon or feet in the shot won't ruin the collection, but may require extra processing to remove.
* Using voice commands on newer GoPro cameras can make life easier.  Try "GoPro Power On", "GoPro Power Off", "GoPro Timelapse On", "GoPro Timelapse Off".  Inspect the camera screen and/or listen for audio feedback to indicate that picture taking has started/stopped.
* Images are best copied directly from the SD card to a laptop, as this seems to preserve timestamps better (and is generally faster).
* Models in Pix4D are best run with Model settings for Step 1, and Map settings for Step 2.  For Step 3, GSD calculations can easily be sub-centimeter; if this is not necessary, set the resolution manually.
* If the area to be modeled is small (< 10 m) relative to GPS error (2-4 m, for GoPro GPS), the scene may not reconstruct at the correct scale and may be tilted.  In this case, having an object of known size to correct the scale in post processing is helpful.  It may be easier to delete the georeferencing information before running the model in Pix4D, as these incorrect estimates could confuse the reconstruction algorithm.
* Over larger areas (e.g, Jack's beach project), drift in the reconstruction may make continuous alignment over the set of images difficult.  MTPs can be used in post to fix these, but using an RTK GPS or multiple (6-12), pre-surveyed *and present in images* ground control points (GCPs) will help image reconstruction.

## Web Resources
* https://community.pix4d.com/t/gopro-on-a-pole/6942

## Academic References
* Arredondo. 2023. [A comparative study of terrestrial photogrammetry and traditional transect methods for monitoring trail conditions in Joshua Tree National Park](https://drive.google.com/file/d/198sClUtbGWT02ui32A2UOvgiPo-jXnXt/view?usp=sharing).
* Balaguer-Puig et al. 2017. [Estimation of small-scale soil erosion in laboratory experiments with Structure from Motion photogrammetry](https://doi.org/10.1016/j.geomorph.2017.04.035).
* Campbell et al. 2018. [Using Near-Surface Photogrammetry Assessment of Surface Roughness (NSPAS) to assess the effectiveness of erosion control treatments applied to slope forming materials from a mine site in West Africa](https://www.sciencedirect.com/science/article/pii/S0169555X18303246?casa_token=j_6vyL06kIIAAAAA:FSdzDk28fNTv5WAF-MdOhBZvxXikbB-RQQPsQD_PbMNdb_V8hxIEDd1YBwsLv_pGuYMKfed6c04).
* Chandler and Buckley. 2016. [Structure from motion (SFM) photogrammetry vs terrestrial laser scanning](https://repository.lboro.ac.uk/articles/Structure_from_motion_SFM_photogrammetry_vs_terrestrial_laser_scanning/9457565/files/17080862.pdf).
* Del Pozo et al. 2020. [Novel Pole Photogrammetric System for Low-Cost Documentation of Archaeological Sites: The Case Study of “Cueva Pintada”](https://www.mdpi.com/2072-4292/12/16/2644).
* Goncalves et al. 2016. [Pole Photogrammetry With an Action Camera for Fast and Accurate Surface Mapping](https://www.researchgate.net/profile/Jose-Goncalves-13/publication/307530594_POLE_PHOTOGRAMMETRY_WITH_AN_ACTION_CAMERA_FOR_FAST_AND_ACCURATE_SURFACE_MAPPING/links/5829a45008ae5095447346a7/POLE-PHOTOGRAMMETRY-WITH-AN-ACTION-CAMERA-FOR-FAST-AND-ACCURATE-SURFACE-MAPPING.pdf).
* Kopysc. 2020. [The use of aerial lidar and structure from motion (SfM) photogrammetry data in analyzing the microtopographic changes on hiking trails on the example of Kielce (Poland)](http://cjees.ro/viewTopic.php?topicId=872).
* Marteau et al. 2016. [Application of Structure‐from‐Motion photogrammetry to river restoration](https://onlinelibrary.wiley.com/doi/full/10.1002/esp.4086?casa_token=Bpm5ORjPnE4AAAAA%3AOoFikMFLThLFtFP-9Eg2LRDB3r0kiALpXIJq1pyJioEwVopO9Xh59bDid4JQfLU9Jq9EMJpNYRJVkyQ). #GoPro
* Paukkonen. 2023. [Towards a Mobile 3D Documentation Solution. Video-Based Photogrammetry and iPhone 12 Pro as Fieldwork Documentation Tools](https://doi.org/10.5334/jcaa.135).
* Wang and Watanabe. 2019. [Impact of Recreational Activities on an Unmanaged Alpine Campsite: The Case of Kuro-Dake Campsite, Daisetsuzan National Park, Japan](https://doi.org/10.3390/environments6030034).
* Wessling et al. 2013. [Structure from Motion for Systematic Single Surface Documentation of Archaeological Excavations](https://i.publiclab.org/system/images/photos/000/009/563/original/Weßling_2014.pdf)
* Wi et al. 2017. [Combining Structure from Motion and close-range stereo photogrammetry to obtain scaled gravel bar DEMs](https://www.tandfonline.com/doi/abs/10.1080/01431161.2018.1530809?journalCode=tres20). #GoPro
* Zehner et al. 2020. [Differences between terrestrial and airborne SFM and MVS photogrammetry applied for change detection within a sinkhole in Thuringia, Germany](http://eprints.bice.rm.cnr.it/20667/1/Proceedings_Geomorphometry_2020_compressed.pdf#page=211).
