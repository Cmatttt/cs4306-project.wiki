# Introduction

### This app is an app that will help people in Texas or people travelling through Texas know the risk of the current county and place the person is in. The app works by taking your current county and place and determining if the area you are at is a low, medium or high risk area due to COVID-19 cases.

***

# Software

## API’S
* Google Places API – To get the place and county of the current location. 
* Apple MapsKit – To get current location and display on mac. 

## Frameworks
* Google places - To get the place and county of the current location. 
* SwiftyJSON – This framework helped me parse through JSON file provided by google places to get the current county.
* AlamoFire – AlamoFire works along with SwiftyJSON to help process the data after parsing.
* Firebase - Firebase is the database we used that stores all counties in Texas with their current population, Active COVID-19 cases(manually updated as of right now) and the percentage of COVID-19 cases that will be extracted to calculate risk.

![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/Screen%20Shot%202020-11-28%20at%204.21.35%20AM.png)
***

# Installation

## Requirements
* A device running IOS 14 or greater.
* Xcode Version 12 or up

## Install
1. Navigate to https://github.com/Cmatttt/cs4306-project and download the whole project.
2. Once downloaded open Xcode and select “Open a project or file”.
3. From there you can navigate to the code downloaded (File may need to be unzipped first).
4. Once Project is open plug in your IOS device via USB.
5. When Xcode finishes preparing your device you may click the “▶️ “ button and the program will install on your device.
