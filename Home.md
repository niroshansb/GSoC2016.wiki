#FINAL REPORT#

----------------------
# Introduction #
This document is meat to be the final report for Google Summer of Code 2016. This report is the reference for people who wants to understand and implement Geotools as a service via ZOO-Project. This document contains all the tutorials and explanations about the work which we carried out as well as this document will explain with some examples. 

#Background#
This project mainly focus on enhancing the capabilities of ZOO-Project by providing JGrasstools functions as services. Secondly, focus on implementing web-based platform for conversion of data from Geopaparazzi and provide data as WFS for furthe use.
ZOO-Project supports several common programming languages in order to connect to varies libraries, models and the Java bindings have not been tested in advanced configurations. On the other hand JGrasstools has been deployed for many desktop GIS and toolkits and it has been not used for web services. Other side is Geopaparazzi is a standalone mobile app for field data collection. It enables user to collect georeferenced field data. After collect the data, we need to convert them for further use by using desktop GIS applications. We should copy the data to computer and manually convert them by using GIS application. For the conversion we need to use applications like STAGE. Then we can use the data for further analysis.
By providing JGrasstools as a service through ZOO-Project,  capabilities of ZOO-Project will be increased, specially capabilities of Java in ZOO-Project will be exposed. As a demonstration, we develop a service to convert data which collected by using Geopaparazzi. Then, it can be converted form anywhere and it can be done by anybody without GIS knowledge. 

#Implementation#

ZOO-Project has many different capabilities and we didn't notice it has been tested in advanced java configurations. On the other hand, JGrasstools has been utilised for many standalone desktop applications and tools such as STAGE, uDig, etc. Therefore, through the GSoC 2016 we have started to integrate them and provide functions of JGrasstools as WPS. After start the development, we have realized by implementing Geotools as a web service we can provide more advanced geospatial functions as web services and we can derive JGrasstools as well. 
Finally we have successfully intgrate Geotools with ZOO-Project and provide Geotools functions as web service. The installation guidlines and instructions are available this URL = [Installation](https://github.com/niroshansb/GSoC2016/tree/master/GeotoolsInZOOProject). We can provide java based web services for the manipulation of geospatial data. We demostrate the usage of Geotools as a web service for basic vector manipulation. You can implement it by referring the following URL [Basic vector service](https://github.com/niroshansb/GSoC2016/tree/master/examples). Installation and implementation have been explained very simply step by step. Anybody can deploy it by referring those tutorials. 
Basically, this has been developed in the local machine and codes and been pushed after testing them,You can see all my commits on this link:
```
https://github.com/niroshansb/GSoC2016/commits/master
```
All the codes, files and tutorials are available on this repository ** https://github.com/niroshansb/GSoC2016 **. Therefore, it can be used as demo application of the geotools services. 

#Examples and Results#
To explain the use of geotools as service, we have developed a service to demonstrate basic vector analysis tool which is similar to basic ogr service in the ZOO-Project. It has several functions, those are listed below;
* Buffer 
* Union 
* Intersection 
* Convex hull
* Simplify 
* Boundary 
* Etc...

The screenshots of the results are shown in the [Result Page](https://github.com/niroshansb/GSoC2016/wiki/Result)

#Conclusion# 
As I feel we have accomplished the main goal of our work. Because the project has been demonstrated and documented the methods to deploy WPS using Geotools as the geoprocessing engine. With that we can implement any type of geospatial manipulation and analysis tool easily. As well as we can deploy the functions of JGrasstools by referring to its classes. 


#what's left to do#
I would like to say successfully provide geotools as service. Through that we can deploy any kind of tool with Java support. We have tested its capabilities. Now we can develop a service for conversion of Geopaparazzi data to shapefiles.

 
   
