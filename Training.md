# [TCP/IP](https://github.com/thomaspingel/advanced_remote_sensing/wiki/TCP-IP)
* Level 1
  * Watch Pingel's Lecture on TCP/IP for Remote Sensing
  * Locate your own IP address.
  * Ping a computer to test whether you can talk to it.
  * Locate the IP address of the computer or sensor you need to talk to.
  * Configure a static IP address to a private network, including its subnet mask, gateway, and potentially DNS servers.
* Level 2
  * SSH into a remote computer and perform some task.
  * SFTP (or FTP) into a server to download some data.
  * Talk to a sensor via its web interface or other dedicated program.
* Level 3
  * Use Wireshark or similar tool to log data from a specific sensor.

# [RTK/PPK GNSS](https://github.com/thomaspingel/advanced_remote_sensing/wiki/RTK-and-PPK-GNSS)
* Level 1
    * Listen to Dr. Pingel's lecture on RTK / PPK GNSS. 
    * Watch videos on [GPS / GNSS](https://www.youtube.com/watch?v=ldusExdni0A), [RTK GPS](https://www.youtube.com/watch?v=ieearzWTCZw), and [PPK GPS](https://www.youtube.com/watch?v=JDxMqNxmPUU).
    * Read the wiki page on [RTK and PPK GNSS](https://github.com/thomaspingel/advanced_remote_sensing/wiki/RTK-and-PPK-GNSS).
    * Our RTK GPS systems are made by Emlid, and they have a [quickstart guide](https://docs.emlid.com/reachrs/rtk-quickstart/) for you to read and [several YouTube videos](https://www.youtube.com/@Emlid/playlists).  E38 Survey Solutions sells Emlids, and they have a [great set of videos](https://www.youtube.com/@e38surveysolutions59/videos), too.  
    * Run some sample data provided by Dr. Pingel.
    * Take the Quiz
* Field Measurements
    * With the [RTK GPS Collection and Processing](https://github.com/thomaspingel/neil/wiki/RTK-GPS-Collection-and-Processing) as your guide, collect your first points.  Take the GPS and survey pole out to capture the location of several service covers around the Old Johnson area.  Make sure you are receiving RTK corrections and you are collecting in FIX mode.  Dr. Pingel or someone already trained will take you for your first collection.  Save your points as a shapefile and/or CSV and email to Dr. Pingel for review (tpingel@binghamton.edu).  Go over the results with Dr. Pingel.
    * Now go out on your own to collect data 9 more times (10 total), collecting some of the same points, some different each time.  The same ones will help you get a sense of the variability of the unit.  
   * Use the device to tag locations of GCPs for a drone scan.  Repeat 5x flights.
   * Reprocess an RTK collection with PPK and compare the results to your RTK collection.
   * Collect a PPK sample of service covers **with NTRIP turned off**.  Run the data and compare to a previous RTK sample.