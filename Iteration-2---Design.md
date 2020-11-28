# Covid-19 Risk Map

***
##  Team Members

***
Ethan Williams, Christian Matthews , Ugonna Oparaochaekwe

## Vision Statement

***

We seek to provide an accessible tool for the public to assess their Covid-19 risk based on their current location. The software will use data such as the user's map location, town population, crowding expectancy, and which buildings they enter to approximate the probability of an infection. The risk could be brought down, for example, if the user indicates they are taking safety precautions, such as wearing a mask.

## Project Features

***
* Map display of the user's current location.
* Reports the overall risk factor of their location automatically (subject to change - could become manual).
* Possible notifications for higher risk areas.
* Minor precaution suggestions to stay safe in certain places.
* Real-time location onscreen updating.
* Settings page to customize experience (notification toggling, location sharing).
* Data is coming from https://github.com/Cmatttt/cs4306-project/blob/master/Texas%20COVID-19%20Case%20Count%20Data%20by%20County.xlsx which is an excel file. This data is updated on https://dshs.texas.gov/coronavirus/additionaldata.aspx


## UML Use Case Diagram

***
![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/UseCase.jpg)

## Key use-cases

***

* When user opens the application, a map of their current location will display automatically.
* Also upon startup, risk assessment algorithm will run, and calculated risk will be displayed.
* The risk assessment algorithm will repeat if the user enters some locations (stores, colleges, etc.).
* Notifications require the use of the algorithm to assess risk (subject to change if impractical).

## UML Class diagram

***
![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/UML%20Class%20Diagram.png)


## Architecture

***
This is an iOS application so we will be developing this using Xcode IDE on macOS with either apple laptops or a VM on a windows machine to allow us to use Xcode. The language we will be mainly using is Swift and we may have some JavaScript as well in the app. We will also utilize the WidgetKit framework in Xcode to create live widgets for the app. The API we plan on using is Google Places API. We will use datasets that contains the cases in each city of Texas and use that to create the city risk report.

Components used
* Google Maps API
* Pods API
* Google Maps Framework
* Google Maps Core Framework
* SwiftUI

## Initial Code

***
Here we have just our initial code that calls the google api using my generated api key to give us our map on a fixed location (MCS building) from here doing this helped me get familiar with Swift programming language and now we have a map to go off of.

![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/CodePic.png)

![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Pictures/AppView_35.jpg)