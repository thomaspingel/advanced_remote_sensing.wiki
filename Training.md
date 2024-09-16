# TCP/IP
* **Locate your own IP address.**
* **Ping a computer to test whether you can talk to it.**
* **Locate the IP address of the computer or sensor you need to talk to.**
* Configure a static IP address to a private network, including its subnet mask, gateway, and potentially DNS servers.
* SSH into a remote computer and perform some task.
* SFTP (or FTP) into a server to download some data.
* Talk to a sensor via its web interface or other dedicated program.
* Use Wireshark or similar tool to log data from a specific sensor.

# RTK/PPK GNSS
* Getting Started
    * [Watch Dr. Pingel's introduction to RTK GPS](https://drive.google.com/file/d/1Qm2fTJY1X-Rn28qrUdCr4uuOK5Hx9u6p/view?usp=share_link).  [[PPTX](https://docs.google.com/presentation/d/1QiKZ-84w2JI-5BlpjAHprcU1Gny-Hp_Z/edit?usp=share_link&ouid=101980480072324211985&rtpof=true&sd=true)] 
    * Watch videos on [GPS / GNSS](https://www.youtube.com/watch?v=ldusExdni0A), [RTK GPS](https://www.youtube.com/watch?v=ieearzWTCZw), and [PPK GPS](https://www.youtube.com/watch?v=JDxMqNxmPUU).
    * Read the wiki page on [RTK GPS Collection and Processing](https://github.com/thomaspingel/neil/wiki/RTK-GPS-Collection-and-Processing), [CORS Correction](https://github.com/thomaspingel/neil/wiki/Applying-a-CORS-correction-to-an-Emlid-Reach-RTK-GPS-unit-(PPK)), and [neilreach](https://github.com/thomaspingel/neil/wiki/neilreach), our own lab's NTRIP (GPS correction) server.
* Our RTK GPS systems are made by Emlid, and they have a [quickstart guide](https://docs.emlid.com/reachrs/rtk-quickstart/) for you to read and [several YouTube videos](https://www.youtube.com/@Emlid/playlists).  E38 Survey Solutions sells Emlids, and they have a [great set of videos](https://www.youtube.com/@e38surveysolutions59/videos), too.  
* Take the Quiz (There is no quiz yet, but there will be!)
## First Measurements
* With the [RTK GPS Collection and Processing](https://github.com/thomaspingel/neil/wiki/RTK-GPS-Collection-and-Processing) as your guide, collect your first points.  Take the GPS and survey pole out to capture the location of several manholes around the Wallace area.  Make sure you are receiving RTK corrections and you are collecting in FIX mode.  Dr. Pingel or someone already trained will take you for your first collection.  Save your points as a shapefile and/or CSV to NEIL projects folder for review.  Go over the results with Dr. Pingel.
* Now go out on your own to collect data 9 more times (10 total), collecting some of the same points, some different each time.  The same ones will help you get a sense of the variability of the unit.  
* Collect points at the [Duck Pond Survey Markers](https://www.nearearthimaginglab.org/lab_reports/2020/2020-03-27/lewis.20200327.pdf).
* Next, use the device to tag locations of GCPs for a drone scan.  Repeat 5x flights.