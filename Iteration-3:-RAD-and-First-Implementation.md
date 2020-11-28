# Covid-19 Risk Map

***
##  Team Members

***
Ethan Williams, Christian Matthews , Ugonna Oparaochaekwe

## Introduction

***
### Purpose of the system

The purpose of this system is to provide users with an app on their phone to let them know of the potential risk of getting COVID-19 in the area they are in. While using this app the user will know based on their location of their risk and be instructed to take proper precaution.

### Scope of the system

This project is being made as a response to COVID-19 and as tensions start lower people are forgetting that we are still in a pandemic and we must protect yourself. This app will serve as a reminder and a tool to let you know how safe the current location you are in is.


### Objectives and success criteria of the project

The objective of this project is to successfully be able to read COVID-19 data from cities in Texas and create an iOS app that will determine risk.

### Definitions, acronyms, and abbreviations
COVID-19, Coronavirus, Flu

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

### Functional requirements

1. This app will use data found from [here](https://dshs.texas.gov/coronavirus/additionaldata.aspx) and incoorerate it in the app
2. The app will use the data that was grabbed to take the population of each city in texas and its current COVID count and create a risk assesment for that city.
3. This app will use google maps and places API and successfully incorporate into the app.
4. The API will be used to determine the type of place the user is currently in
5. Based on each place a risk will be created for that place.
6. The app will take the users current location and display that cities risk assessment and the places risk.

### Non functional requirements

***

### Usability
* The app will only work if user grants the app access to current location
###  Reliability
* The app will be able to successfully determine the location of user and display risk assessment.
###  Performance
* The app will be bug free and not crash while using it.
###  Supportability
* This app will only support iOS apps and will not work for Android or Google phones.



## System Models

***
### Scenarios

The scenarios integral to this software occur when a user enters a building, zone, or other area. The program is meant to determine the probable risk based on statistical as well as location specific information. The possible scenarios include: The user enters a high, medium, or low risk area. The user is then notified of the projected risk, and can use this assessment to take proper action.

### Use Case Model

![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/UseCase.jpg)

### Object Model

![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/Object_Domain_Model.png)

### Dynamic Model

![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/Sequence%20Diagram-1.png)

### User Interface-Navigational Paths and screen mockups

![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/Screen%20Shot%202020-11-28%20at%201.23.01%20AM.png)

# First Implementation

***
The code for our first implementation is [here](https://github.com/Cmatttt/cs4306-project/blob/master/CS/ViewController.swift) The code request access from user to get their location. Once location is had it displays the area of the the location, next is to add a point on the exact location. Code needed to be added [here](https://github.com/Cmatttt/cs4306-project/blob/master/CS/Info.plist) to create the message requesting access to location. Here is what the app looks like so far.

![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/impl3pic.png)