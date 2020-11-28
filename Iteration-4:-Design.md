# Covid-19 Risk Map

***
##  Team Members

***
Ethan Williams, Christian Matthews , Ugonna Oparaochaekwe

## Introduction

***
### Purpose of the system

The purpose of this system is to provide users with an app on their phone to let them know of the potential risk of getting COVID-19 in the area they are in. While using this app the user will know based on their location of their risk and be instructed to take proper precaution.

### Design goals

Our design goal is to design a UI that is easily accessible for any user with clear and easy to read text that is easy on the eyes.

### Definitions, acronyms, and abbreviations
Covid-19: Corona virus, Corona, Flu

### References

* [Data being grabbed from here](https://dshs.texas.gov/coronavirus/additionaldata.aspx)

* <https://developer.apple.com/library/archive/documentation/ToolsLanguages/Conceptual/Xcode_Overview/NavigatingYourWorkspace.html>

* <https://developers.google.com/maps/documentation/ios-sdk/start>

* <https://guides.cocoapods.org/using/getting-started.html>

* <https://developer.apple.com/documentation/corelocation/>

* <https://developer.apple.com/documentation/corelocation/cllocationmanager>

### Overview

## Current system

***

Currently the System grabs the users location (with permission) and places that location on the map. from here we will be able to call the data file to create the algorithm to create the risk assessment then display the risk.

## Proposed system

***

### Overview

The goal of this system is to have a handheld tool for Texas residents to have to be able to know the risk of where they are at whether they are traveling or going to the store. Having a tool like this could help users know their risk and could help make a decision on where to stop to take a break while traveling.

### Subsystem decomposition
![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/Object_Domain_Model.png)

### Hardware/software mapping

![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/hwswMapping.jpg)

### Access control and security

![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/Access%20Matrix%202.png)

### Global software control

This software works by taking the users current location and using Google Places API it will find the type of place they are at then it will run the algorithm on their city to determine the risk of that certain area.

### Boundary conditions

***

## Subsystem services
![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/Sequence%20Diagram-1.png)

![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/Software%20Development.png)