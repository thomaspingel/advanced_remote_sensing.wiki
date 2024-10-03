# [TCP/IP](https://github.com/thomaspingel/advanced_remote_sensing/wiki/TCP-IP)
## Level 1
* Watch [Dr. Pingel's Lecture on TCP/IP for Remote Sensing](https://youtu.be/xMle868NktM).
* Read the [TCP/IP for Remote Sensing](https://github.com/thomaspingel/advanced_remote_sensing/wiki/TCP-IP-for-Remote-Sensing) wiki page.
* Locate your own IP address.
* Ping a computer to test whether you can talk to it.
* Locate the IP address of the computer or sensor you need to talk to.
## Level 2
* SSH into a remote computer and perform some task.
* SFTP (or FTP) into a server to download some data.
* Talk to a sensor via its web interface or other dedicated program.
## Level 3
* Configure a static IP address to a private network, including its subnet mask, gateway, and potentially DNS servers.  Demonstrate that with this configuration you're able to successfully navigate the internet / ping a remote server using that connection.  Be sure to document your connection.  This will work most easily with a home Wi Fi system.
* Use Wireshark or similar tool to log data from a specific sensor.

# [RTK/PPK GNSS](https://github.com/thomaspingel/advanced_remote_sensing/wiki/RTK-and-PPK-GNSS)
## Level 1
* Listen to Dr. Pingel's lecture on RTK / PPK GNSS. 
* Watch videos on [GPS / GNSS](https://www.youtube.com/watch?v=ldusExdni0A), [RTK GPS](https://www.youtube.com/watch?v=ieearzWTCZw), and [PPK GPS](https://www.youtube.com/watch?v=JDxMqNxmPUU).
* Read the wiki page on [RTK and PPK GNSS](https://github.com/thomaspingel/advanced_remote_sensing/wiki/RTK-and-PPK-GNSS).
* Our RTK GPS systems are made by Emlid, and they have a [quickstart guide](https://docs.emlid.com/reachrs/rtk-quickstart/) for you to read and [several YouTube videos](https://www.youtube.com/@Emlid/playlists).  E38 Survey Solutions sells Emlids, and they have a [great set of videos](https://www.youtube.com/@e38surveysolutions59/videos), too - watch at least 1 of these.  
* Run [some sample data](https://drive.google.com/file/d/1vVV3xy0KyI-Faae6x-TpT-vhr4oH679t/view?usp=drive_link) provided by Dr. Pingel. [[video walkthrough](https://youtu.be/dG3tnjht7i0)]
## Level 2
* With the [RTK GPS Collection and Processing / First Time Setup](https://github.com/thomaspingel/advanced_remote_sensing/wiki/RTK-and-PPK-GNSS#first-time-setup) as your guide, configure an Emlid Reach RS unit to use your phone's hotspot and to receive RTK corrections from NY State.
* With the [RTK GPS Collection and Processing / RTL for GCPs](https://github.com/thomaspingel/advanced_remote_sensing/wiki/RTK-and-PPK-GNSS#rtk-for-gcps) as your guide, collect your first points using RTK.  Take the GPS and survey pole out to capture the location of several service covers around the Old Johnson area.  Make sure you are receiving RTK corrections and you are collecting in FIX mode.  Dr. Pingel or someone already trained will take you for your first collection.  Save your points as a shapefile and/or CSV and email to Dr. Pingel for review (tpingel@binghamton.edu).  Make sure your shapefile has been repaired (Define Projection) to be in EPSG 6319 (NAD83(2011)).  Go over the results with Dr. Pingel.
* Reprocess an RTK collection with PPK and compare the results to your RTK collection.
## Level 3
* Collect a PPK sample of service covers **with NTRIP turned off**.  Run the data and compare to a previous RTK sample.
* Use the device to tag locations of GCPs for a drone scan.  Repeat for a total of five flights.
## Level 4
* Set up a tripod over a service cover with an Emlid set to record for at least 15 minutes.  While doing so, collect a sample of 10 service covers in RTK mode using a second "rover" Emlid.  When done, pull the logs from the Emlids, and send the "base" log to OPUS for processing.  Use the OPUS response to get the position of the "base" service cover, and then use that coordinate with PPK to re-estimate the positions of your 10 service covers.  Compare the results of the OPUS PPK vs your RTK results.

# [Structure from Motion](https://github.com/thomaspingel/advanced_remote_sensing/wiki/Photogrammetry-and-Structure-from-Motion-(SfM))
## Level 1
* Listen to Dr. Pingel's lectures on Structure from Motion photogrammetry.
* Run the images for Pix4D's Quarry dataset in Drone2Map using 3D settings.  Be sure to set options to export the 3D model SLPK and OBJ. Load orthophotos and 3D models into ArcGIS Pro.
* Run the images for Pix4D's Quarry dataset in WebODM using 3D Model settings.  Inspect using the native interface.
* Run the images for Pix4D's Quarry dataset in Pix4DMapper using 3D Model settings.  Inspect using the native interface.

## Level 2 
* If you have access to Pix4DMapper or Pix4DMatic, run the images for Pix4D's Quarry dataset in that software.  
* Inspect the output of SfM software (point clouds AND models) using CloudCompare.
* Complete [Web Course on ArcGIS Drone2Map Basics](https://www.esri.com/training/catalog/64230211c03c5310fbd869dc/arcgis-drone2map-basics/?srsltid=AfmBOopJmbefGbbFzSAi2p_Yb2N5FcLTRS1h1iRpxMSntH5f9vOeqFZu).
* Download three more [sample NEIL datasets](https://github.com/thomaspingel/advanced_remote_sensing/wiki/Photogrammetry-and-Structure-from-Motion-(SfM)#sample-datasets) and reconstruct them.  Some of these are difficult and will not reconstruct easily.  This is normal!  These datasets will push you to work through common problems in reconstruction.  Show each reconstruction to Dr. Pingel before proceeding to the next.
* Reconstruct the Old Johnson dataset in a software of your choice using GCPs that you collect with the RTK GPS.


## Level 3
* TBA, but this will involve original data collection, RTK/PPK correction, and GCP use.


# [Terrestrial and Pole Photogrammetry](https://github.com/thomaspingel/advanced_remote_sensing/wiki/Terrestrial-Structure-from-Motion-or-Pole-Photogrammetry)
## Level 1
* Complete Level 1 of Structure from Motion
* Watch [Dr. Pingel's Lecture on Terrestrial and Pole Photogrammetry](https://youtu.be/lX7W9WE9eY8)
* Use two of RoomPlan, Scaniverse, SiteScape, 3D Scanner, Polycam, RealityScan, or Pix4Dcatch to capture a scene.
* Run the sample pole photogrammetry dataset for Owens Park using Pix4DMapper or other SfM software. Pix4DMapper strongly recommended.
* Use a GoPro on a pole to capture a few hundred images of a small place of interest using pole photogrammetry techniques (camera oriented down, but don't get your feet).  Run these through Drone2Map, WebODM, or Pix4D Mapper or Matic.  Pix4DMapper is strongly recommended.

# [UAV Piloting / Drone Flying](https://github.com/thomaspingel/advanced_remote_sensing/wiki/Drones---UAVs)
## Level 1
* Practice flying the [Beta FPV](https://github.com/thomaspingel/advanced_remote_sensing/wiki/Drones---UAVs#beta-fpv) INDOORS and complete the Basic Test of Piloting Skill (box flight including heading change with two intermediate landings and take-offs) 
* Practice flying the [DJI Avata](https://github.com/thomaspingel/advanced_remote_sensing/wiki/Drones---UAVs#dji-avata) INDOORS and complete the Basic Test of Piloting Skill (box flight including heading change with two intermediate landings and take-offs) 
