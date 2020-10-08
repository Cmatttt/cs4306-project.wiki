# Covid-19 Risk Map

***
##  Team Members

***
Ethan Williams, Christian Matthews , Ugonna Oparaochaekwe

## Vision Statement

***

We seek to provide an accessible tool for the public to assess their Covid-19 risk based on their current location. The software will use data such as the user's map location, town population, crowding expectancy, and which buildings they enter to approximate the probability of an infection. The risk could be brought down, for example, if the user indicates they are taking safety precautions, such as wearing a mask. These calculations will be made by charting the user's data with the CDC's online data (and perhaps data from other reliable sources). Hopefully, the risk assessment our app will give can help people make more informed decisions during the pandemic. The app could also include an individual danger level, depending on a user's information (age, health conditions, etc.).

## Project Features

***
* Location tracking to see what public places the user visits
* Reports the overall risk factor of the city they are in.
* Possible notifications for higher risk areas
* Minor suggestions to stay safe in certain places
* Real-time or iterative location tracking options
* Mobile and widget integration

## UML Use Case Diagram

***
![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/UML.png)

## UI Sketches

***
![alt text](https://github.com/Cmatttt/cs4306-project/blob/master/Sketch.png)
## Key use-cases

***

* Grab users location.
* Use grab the city the user is in and find the number of cases of that city in data set
* algorithm takes the population of city and number of cases and creates overall risk report for that city.
* Use API key authenticate request to API.
* give the API the users location.
* API then takes the location and finds out where the user is (A store, mall, school, etc).
* App will take that info from the API.
* App will take then calculate risk factor of being in that location based on algorithm created.
* The algorithm will consist of 3 categories. Low, Medium and High risk areas.

## Architecture

***
This is an iOS application so we will be developing this using xCode IDE on mac OS with either apple laptops or a VM on a windows machine to allow us to use xCode. The language we will be mainly using is Swift and we may have some JavaScript aswell in the app. The API we plan on using is Google Places API. We will use datasets that contains the cases in each city of texas and use that to create the city risk report.