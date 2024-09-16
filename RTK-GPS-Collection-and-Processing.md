The Emlid RS2, RS3, and M2 are multi-band RTK/PPK GNSS receivers that operate in the L1, L2, and L5 bands. They are capable of 2 cm accuracy. The RS2 and RS3 are generally used for surveying ground control points for UAV flight operations. The M2 is much smaller, and is often integrated with other devices such as drones or lidar. The Emlid GPS devices have several functions: First, they work as data loggers.  Anytime the units are on they will record raw data in Rinex 3.03 format (this is configurable). Second, they can both supply and receive corrections.  Any unit can function as a base or as a rover.  Corrections can be transmitted via WiFi, Bluetooth, serial adapter, LoRa radio signal, or cell network (with a SIM card / data plan).

[Emlid has a great YouTube Channel](https://www.youtube.com/@Emlid) with tutorials and [each unit has a documentation page](https://docs.emlid.com/reachrs3/).

<img src="https://github.com/user-attachments/assets/858ab51c-86a4-487e-afde-3f11ce0f5681" height="350">



#### The lab has several RTK GPS devices, including:
* One [Emlid Reach M2](https://emlid.com/reach/) unit.  These look much like the M+ units but have a larger, conical-ish antenna (the [HC871](https://www.tallysman.com/product/hc871-dual-band-helical-antenna/)).
* Two [Emlid Reach RS2](https://emlid.com/reachrs2/) (antenna height is 134 mm above the base = 0.134 m)
* One [Emlid Reach RS3](https://emlid.com/reachrs3/) (antenna height is 134 mm above the base = 0.134 m)
* Dr. Pingel owns two original [Emlid Reach module](https://docs.emlid.com/reach/) devices and an M2 unit.  There's [some discussion](https://community.emlid.com/t/right-tool-antenna-for-the-right-job-patch-versus-helical-on-m2-for-ground-use/28106) that a [Harxon/Swiftnav GPS500](https://www.swiftnav.com/resource-files/GNSS%20Antenna/v1.2/Specification/SwiftNav%20Mini%20Survey%20Antenna%20GPS500%20Specifications%20v1.2.pdf) might be better for ground work using the M2.

#### First Time Setup
* Power on the unit by long-pressing the button.  Power-off is also a long-press.  If indoors, place the unit near a window.  The unit must either see satellites or be on a known Wi-Fi network when you start it.
* Unless a known WiFi network is in range, it will create its own network with name that starts with "Reach" (with four hexidecimal characters to indicate a unique ID, e.g., "Reach:FA:6F").  Connect to that WiFi with your device (usually smartphone, but also works with a laptop).  The default password (not PIN) in emlidreach.  
* Once connected, you can control the unit with the Emlid Flow app (Android or iPhone), or via a webserver at https://192.168.42.1.  
* You'll use your phone as a hotspot, through which the Emlid can receive RTK corrections.  Set up your hotspot, and then navigate to the Wi-Fi configuration page and add your hotspot.  It will stop its own Wi-Fi network and connect to yours.  Refresh your connection.  If using a phone, Emlid Flow should find it right away, and indicate its IP address.  If using a computer, connect to your phone's hotspot, and then browse to the IP address indicated by Emlid Flow.  **NEVER CONFIGURE AN EMLID REACH TO USE A SCHOOL WI-FI HOTSPOT.**  Security settings on the school network make it difficult to control the unit.  
* Under "Correction input", configure the unit to connect to the [New York State Spatial Reference Network (CORS / Real Time Network)](https://www.cors.dot.ny.gov).  Once configured, take the unit to where it can see enough satellites to acquire a signal, and verify that corrections are coming in on the status screen.  Corrections won't be received if the unit doesn't know its position.
    * Address: rtn.dot.ny.gov
    * Port: 8080
    * mount point: near_msm
    * The datum is NAD83(2011) EPOCH 2010 MYCS2.  Heights produced from this network are related to the reference ellipsoid for NAD83, GRS80. [[source](https://cors.dot.ny.gov/SBC/Home/CustomMenuPage/27)]
* Under "Logging" make sure that Raw Data is being logged at its full rate to RINEX 3.03, that Position track is set to LLH, that Base correction is set to RTCM3, and that recording is active.

<img src="https://github.com/user-attachments/assets/705f62fa-2ba8-44ef-b8a5-ef33810b8a4a" height="400">


# RTK for GCPs
* Start your phone hotspot that you have configured the Emlid to connect to.
* Attach the Emlid to a 2 meter survey pole outdoors and start it up.  Wait a minute or so.  It should connect to your hotspot.  Verify this in your phone.
* Start the Emlid Flow app.  Check the status to make sure you have a position and are receiving corrections.  If using the RS3, enable the IMU at this time if you wish to enable tilt compensation.  Verify that you are receiving FIXes and not FLOAT or SINGLE.
* Click on survey.  Create a new project (+ in upper right).  Name the project.  If your corrections are coming in as WGS84/ITRF, then you can choose output coordinates.  If not (as is the case with the NY CORS corrections), you must leave this as-is.  Set pole height appropriately.  This is generally 2 meters.  Set survey settings to FIX ONLY and AVERAGING (10 sec).  Set TILT COMPENSATION for RS3 if desired.
* Sample points.
* When complete, project can be exported as CSV, SHP, KML, and many other formats.  CSV and SHP are recommended at a minimum.
* If you used the NY State CORS network, your data are in EPSG 6319 (2D version is 6318).  For your SHP, you'll need to Define Projection in ArcGIS Pro to "repair" the location, since Emlid will assume it is WGS84 (EPSG 4979, or 4326 for 3D). 


# PPK for GCPs
* If RTK is not available or post-processing is required, download [Emlid Studio](https://emlid.com/emlid-studio/).  Choose "Stop and Go with Emlid Flow" as your processing option.
* You'll need the "Rover" RINEX file.  This is the file on the Emlid Reach under Logging -> Record Logs -> And the log that corresponds to the time you gathered data.  Download that and transfer it to your PC.  Unzip it.  You'll drag the "o" file (e.g., Reach_raw_20240204002129.24O) to the "Rover" box in Emlid Studio AND the "p" file (e.g., Reach_raw_20240204002129.24P) to the "Navigation" box.
* Download the CORS data.  This is most easily done by browsing the HTTP structure based on the 4-character station name ("NYBS" for Binghamton) and the date ([example](https://geodesy.noaa.gov/corsdata/rinex/2024/sep16/nybh/)).  Download these files.  Unzip and drag the "o" file (e.g., nybh260a.24o) to the "Base" box.
    * Dates correspond to UTC time.
    * Note that RINEX data are  initially collected at 1 hour intervals.  These are generally aggregated into single whole-UTC-day files the next day.  The hourlies are deleted after 2 days.  
    * After 30 days the [data are downsampled to 30 seconds](https://beta.ngs.noaa.gov/CORS/data_policy.shtml) and daily values after 6 months, so get your data quickly!  Data should still be available via [NCEI](https://www.avl.class.noaa.gov/saa/products/search?datatype_family=CORS), but this is much more cumbersome.
    * RINEX data can also be downloaded from the cors.dot.ny.gov site.  Usefully, the site can create "Virtual RINEX" files for specific intervals.
* Hit Process to start processing this data.
* Drag the project CSV file to "Project from Emlid Flow" box and hit Start.  The results will be mapped to the screen.  You'll likely want to keep only FIX values.  
* Hit "Show Result Files" to see the output data.  You'll like want the output CSV file.  Remember that these are still in the coordinate system of the CORS correction.


#### Emlid GPS Use
* For full documentation, read the <a href="https://docs.emlid.com/reachrs/quickstart/">quick start guides</a>.
* The Emlid GPS devices have several functions:
* First, they work as data loggers.  Anytime the units are on they will record raw data in Rinex 3.03 format (this is configurable).
* Second, they can both supply and receive corrections.  Any unit can function as a base or as a rover.  Corrections can be transmitted via WiFi, Bluetooth, serial adapter, or LoRa radio signal.

#### Connecting to a unit via WiFi
* Emlid GPS units can be accessed through a web server that the unit itself will start/host.  The easiest way to interface is through a web browser, or with the [ReachView app](https://play.google.com/store/apps/details?id=com.reachview&hl=en_US) for phones/tablets.  If you've never configured it to use a WiFi network at your location, this will be the best way to communicate with the unit.
* If no previous wifi network has been configured, or in range, <b>units will create their own WiFi hotspot</b> called something like "emlid.reach".  Connect to this wifi network via your computer or phone with the password "emlidreach".  To control the unit go to <a href="http://192.168.42.1" target="_blank">192.168.42.1</a> in a browser window, or use the ReachView software.  
* <b>However, units will first try to connect to any preconfigured WiFi network</b>.  If this is the case, it will get an IP assigned to it by the network.  To control with the ReachView app, just make sure your phone is on the same wifi network as the Emlid GPS.  To access via a browser, you'll need to find out the IP address of the unit.  To find out what this is, you can first connect with Reachview and see the address there.  Or you can log into the router and find its IP address, or use a network scan utility.  Emlid recommends [Zenmap](https://nmap.org/zenmap/) for Windows, [nmap](https://nmap.org/) for Linux, or [fing](https://play.google.com/store/apps/details?id=com.overlook.android.fing&hl=en_US) for Android.  At home, for instance, your subnet might be something like 192.168.1.x, and the unit will get assigned an IP on that subnet like 192.168.1.62. 


#### CORS Correction
* Data from the units can be post-processed using a nearby Continuously Operating Reference Station (CORS).
* For more information on how to do this, please [see this guide](https://github.com/thomaspingel/neil/wiki/Applying-a-CORS-correction-to-an-Emlid-Reach-RTK-GPS-unit-(PPK)).

#### Real-Time Correction
* Real Time Correction requires a nearby operating Reach unit or a connection to another correction service (e.g., [UNAVCO](https://www.unavco.org/instrumentation/networks/status/all/realtime)).  Reach units can send out corrections via serial connection (wired connector), Bluetooth, and directly as peers via WiFi, or by connecting to an NTRIP Caster (see below).  The M+, M2, RS+ and RS2 can also send out corrections via integrated LoRa radio (nominal 8 km range, [but can go farther](https://emlid.com/pushing-the-limits-of-lora/)).  Transmission via LoRa is limited by the bitrate, and so RTCM message frequency may need to be lowered from IP-based settings to effectively transmit the data.
* In practice, it seems easiest to use LoRa when transmitting locally, and to use NTRIP when transmitting over a larger distance.
* New York State DOT has a CORS network you can access for free once you register at [cors.dot.ny.gov](https://cors.dot.ny.gov/).
    * Address: rtn.dot.ny.gov
    * Port: 8080
    * mount point: browseable but probably near_msm, or NYBH (port 8082, though this didn't work on testing).
* A map of UNAVCO's RTK NTRIP stations [is here](https://www.unavco.org/instrumentation/networks/status/all/realtime).  Instructions for accessing the streams are [here](https://www.unavco.org/data/gps-gnss/real-time/real-time.html), and they require a username and password to connect.  
    * Address: rtgpsout.unavco.org
    * Port: 2101
    * Mount point: browsable, but BLA1_RTCM3 is Blacksburg, P779_RTCM3 is Charlotte.  UNPM (in Puerto Morelos) is also available. 
* The range of the NTRIP correction from the base station is limited (nominally 10 km for RS+ and 60 km for RS2 [[source](https://docs.emlid.com/reach/common/tutorials/placing-the-base/#ways-to-set-the-base)]).  
* <b>If you're doing a correction in the field</b>, the unit will average over a period of time (configurable 2-30 minutes) and use this as its base location.  This will produce estimates that are relatively, but not absolutely accurate (in reference frame terms).  In the field, it's best to position the correction unit over a known point (e.g., from [OPUS](https://geodesy.noaa.gov/opusmap/)), or find the position ahead of time (> 2 hour observation that's then CORS corrected).

#### Online Resources
* <a href="https://webapp.geod.nrcan.gc.ca/geod/tools-outils/ppp.php?locale=en">Canada PPP Service</a>
* NGS <a href="https://www.ngs.noaa.gov/opusmap/">OPUS</a>, <a href="https://www.ngs.noaa.gov/NGSDataExplorer/">Survey Benchmarks</a>, and <a href="https://www.ngs.noaa.gov/CORS/">CORS</A> (or via <a href="ftp://geodesy.noaa.gov/cors/rinex/2020">FTP</a> / <a href="https://github.com/thomaspingel/neil/wiki/Julian-Day-Tables">julian day</a>) stations, including the nearby <a href="ftp://geodesy.noaa.gov/cors/rinex/2020/094/ls04/">Roanoke</a> station 
* RTK2GO for creating/sharing NTRIP casters [<a href="http://monitor.use-snip.com/map">map</a>]
* Download page for <a href="https://docs.emlid.com/reachrs2/common/tutorials/gps-post-processing/">latest version of RTKPOST software</a> for Emlid Reach specifically
* <a href="https://www.unavco.org/instrumentation/networks/map/map.html#!/@39.36633652502516,-60.23856237785871,3.000z?network=nota,nota%20affiliated,polar,pi,other&view=horizontal">UNAVCO map</a> of stations, including the local <a href="https://www.unavco.org/instrumentation/networks/status/nota/overview/BLA1">BLA1 station</a> 
* Geoid Converters include: [1](https://vdatum.noaa.gov) [2](https://ngs.noaa.gov/NGSDataExplorer) [3](https://metzgerwillard.us/geoidge/geoidge.html) [4](https://ngs.noaa.gov/GEOID/GEOID12B/computation.html)
* [UNAVCO Geoid Height Calculator](https://www.unavco.org/software/geodetic-utilities/geoid-height-calculator/geoid-height-calculator.html)
* https://epsg.io/transform#s_srs=7789&t_srs=4326
* https://www.researchgate.net/post/Is_there_a_way_to_convert_the_ITRF2014_coordinate_to_WGS84_coordinate#:~:text=ITRF2014%20uses%20GRS%2080%20ellipsoid,m%20and%20inverse%20flattening%3D298.257223563.
* https://www.researchgate.net/post/Is_there_a_way_to_convert_the_ITRF2014_coordinate_to_WGS84_coordinate#:~:text=ITRF2014%20uses%20GRS%2080%20ellipsoid,m%20and%20inverse%20flattening%3D298.257223563.
* [OmniSTAR](https://www.omnistar.com/support/downloads) has a number of downloads, including RTCM readers and decoders.
* [GPS Extension Cable](https://www.ebay.com/itm/321897911359) for Emlid units.
* https://www.ngs.noaa.gov/CORS/Articles/SolerWGS84(G1674)-to-NAD83(2011).pdf
* Neat API for calculating GEOID heights for NAD83 models: https://geodesy.noaa.gov/web_services/geoid.shtml, and [example](https://geodesy.noaa.gov/api/geoid/ght?lat=37.2340904&lon=-80.4135749&model=14).
* https://www.xyht.com/surveying/the-new-datum-and-real-time-gnss-networks/
* https://www.hackster.io/news/tinkerrtk-adds-centimeter-gps-accuracy-to-projects-with-open-source-modules-e2a22731da9b
* https://www.youtube.com/watch?v=_DWJik9jUh4 (video walkthrough of the above)
* <A href="https://docs.emlid.com/reach/common/tutorials/gps-post-processing/" target="_blank">Emlid Reach RTK Docs: Post Processing</a>
* <A href="https://bad-elf.com/pages/post-processing-gnss-data-with-rtklib-introduction">Bad Elf: Post-Processing with GNSS Data with RTKLIB</a>
* https://gpsd.gitlab.io/gpsd/ppp-howto.html
* <a href="http://www.rtk2go.com/?fbclid=IwAR28Dsi1ZfuULRAmP3OEpcSwdLyeNTT3etxh1PNkaiL8ZJ_AtxshIivDKGs">NTRIP Casters for Precision Agriculture</a>
* See also <a href="https://documents.cast.uark.edu/emlidreach/Guide3.html">Chad Hill's guide</a> from U Arkansas
* https://community.emlid.com/t/ppk-point-extractor-software/12822
* SNIP guide on datums: https://www.use-snip.com/kb/knowledge-base/converting-nad83-to-wgs84/
* E38 Survey Solutions webinar on Emlid Studio: https://youtu.be/frZgX9MRbpg
* Positions for all CORS sites in ITRF are here: https://geodesy.noaa.gov/corsdata/coord/coord_14/itrf2014_geo.comp.txt
* In NAD83 https://geodesy.noaa.gov/corsdata/coord/coord_14/nad83_2011_geo.comp.txt

#### Academic References
* Bertin et al. 2022. [Assessment of RTK Quadcopter and Structure-from-Motion Photogrammetry for Fine-Scale Monitoring of Coastal Topographic Complexity](https://doi.org/10.3390/rs14071679).
* Bolkas. 2019. [Assessment of GCP number and separation distance for sUAS surveys with and without GNSS-PPK positioning](https://doi.org/10.1061/(ASCE)SU.1943-5428.0000283). [[ascelibrary.org](https://ascelibrary.org/doi/pdf/10.1061/%28ASCE%29SU.1943-5428.0000283?casa_token=2Hd3T-l6bVEAAAAA:RWtWc161fJfZBexB4GY7a3oq5Rh80jdC3l4Ph67yF7pYDmk4BIJoE-tYrsWzS2lEw1Pk8T7BIM1L)]
* Eriksson. 2016. [RTK Positioning of UAS](https://hdl.handle.net/20.500.12380/246159).
* Pingel et al. 2021. [Deriving Land and Water Surface Elevations in the Northeastern Yucatán Peninsula using PPK GPS and UAV-based Structure from Motion](https://dx.doi.org/10.1080/23754931.2021.1871937). [[archive](https://drive.google.com/file/d/1Anbcroyy7jTZeEQJOvRlCmoQJHQFu8RL/view?usp=sharing)]
* Taddia et al. 2020. [Coastal mapping using DJI Phantom 4 RTK in PPK mode](https://doi.org/10.3390/drones4020009).
* Tamastik et al. 2019. [UAV RTK-PPK Method - An optimal solution for mapping inaccessible forested areas?](https://doi.org/10.3390/rs11060721) 
* Zhang et al. 2019. [Evaluating the potential of post-processing kinematic (PPK) geoferencing for UAV-based SfM](https://doi.org/10.5194/esurf-7-807-2019).

