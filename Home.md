# FINAL REPORT

----------------------
# Introduction 
This document is meant to be the final report for Google Summer of Code 2016. This report is the reference for people who wants to understand and implement Geotools as a service via ZOO-Project. This document contains every tutorials, explanations  and explanations related the work which we carried out during the summer.

Author	    : Niroshan Sanjaya

Mentor #1 : Gérald Fenoy

Mentor #2 : Andre Antonello 


# Background

This project mainly focus on enhancing the capabilities of the ZOO-Project WPS server by providing the JGrasstools functions as WPS Services. The project also focus on implementing a web-based platform to convert and publish the data available from the Geopaparazzi software as Web Feature Service (WFS) for further use.

Geopaparazzi is a standalone mobile app for field data collection. It enables user to easily collect georeferenced field data. After collecting the data, it often needs to be manually copied and converted for further use inside desktop GIS applications. Such conversion usually happens using applications like STAGE which is availble in GeoPaparazzi.

ZOO-Project supports several common programming languages and is able to connect to various existing libraries and models, but its Java bindings were not heavily tested in advanced configurations before this work. The deployment and use of the JGrasstools as Web Services also needed to be designed, implemented and tested.

Exposing JGrasstools as WPS through ZOO-Project thus benefits to both software. Data conversion  can now somehow be automated and simplified  in Geopaprazzi, and capabilities of ZOO-Project are increasing, espcially regarding the completness and robustness of its Java langage support.

The implementation of such ZOO Java Service is explained in this document and the first results are presented. The ability to process Geopaparazzi data on the Internet is already a usefull achievement as it allow users without GIS knowledge to use this tool in a simple way and form anywhere .

# Implementation

ZOO-Project has many different capabilities but we didn't notice it has been tested in advanced Java configurations. On the other hand, JGrasstools has been utilised for many standalone desktop applications and tools such as STAGE, uDig, etc. Therefore, through the GSoC 2016 we have started to integrate them and provide functions of JGrasstools as WPS. After starting the development, we realized that implementing Geotools as a web service can provide more advanced geoprocessing web services and can also be derived to JGrasstools as well. Finally we have successfully integrate Geotools with ZOO-Project and provide Geotools functions as Web Service. The installation guidelines and instructions are available at this URL :

https://github.com/niroshansb/GSoC2016/tree/master/GeotoolsInZOOProject

This provides Java based Web Services for the manipulation of geospatial data, and demonstrates the use of Geotools as a Web Service for basic vector data manipulation.  It can be implemented following the instructions available at the following URL:

https://github.com/niroshansb/GSoC2016/tree/master/examples

Installation and implementation have been explained in a very simply way with step by step instructions. Anybody can deploy it by referring to those tutorials. Basically, this has been developed in the local machine and codes and been pushed after testing them. You can see all my commits following this link:

https://github.com/niroshansb/GSoC2016/commits/master

All the codes, files and tutorials are available on this Github repository:

 https://github.com/niroshansb/GSoC2016/ 

# Examples and Results 
In order to explain the use of geotools as service, we have developed a service to demonstrate basic vector analysis tool which is similar to the basic ogr service available in the ZOO-Project. It has several functions which are listed below;

* Buffer 
* Union 
* Intersection 
* Convex hull
* Simplify 
* Boundary 

The screenshots of the results are shown at the following URL :

https://github.com/niroshansb/GSoC2016/wiki/Result

# Conclusion 
The main goal of our work has been accomplished. The project has led to the implementation , demonstration and documentation of innovative methods to use Geotools and  JGrasstools  as a WPS geoprocessing engine. It allows to implement any type of geospatial manipulation and analysis tools easily.

This Project evolve  to increase the capabilities of ZOO-Project and it expose the new area of functionalities in the ZOO-Project. Geotools and JGRASStools were limited to desktop applications, it has been extended to web based applications through this project. It helps to increase the options and usage of other applications such as Geopaparazzi as well. This project able to integrate different aspects of projects together. That added extra value for this project and it helps for Open Source Software development.

# what's left to do
I would like to say successfully provide geotools as service. Through that we can deploy any kind of tool with Java support. We have tested its capabilities. Now we can develop a service for conversion of Geopaparazzi data to shapefiles.

 
   
