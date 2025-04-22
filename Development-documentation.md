## Overview
This app is to record user's running logs, and provide some brief reports.

## Developing Environment
1. \.Net SDK 8\.0
2. Git & Github

## Get the application source code
> git clone https://github.com/henrylt/CS690-FinalProject.git

## Run the application
> cd RunningLogSln/RunningLog
then
> dotnet run

## Application structure
RunningLogSln{ <br/>
&ensp; &ensp; RunningLog{ <br/>
 &ensp; &ensp; &ensp; &ensp; user-runninglogs.txt  <br/>
 &ensp; &ensp; &ensp; &ensp; CreatAccountUI.cs <br/>
 &ensp; &ensp; &ensp; &ensp; LogInUI.cs <br/>
 &ensp; &ensp; &ensp; &ensp; LogProcessUI.cs <br/>
 &ensp; &ensp; &ensp; &ensp; Program.cs <br/>
 &ensp; &ensp; &ensp; &ensp; Running.cs <br/>
 &ensp; &ensp; &ensp; &ensp; RunningLog.csproj <br/>
 &ensp; &ensp; &ensp; &ensp; RunningLogs.cs <br/>
 &ensp; &ensp; &ensp; &ensp; RunningLogUI.cs <br/>
  &ensp; &ensp; &ensp; &ensp; User.cs <br/>
                  &ensp; &ensp;  } <br/>
             } <br/>


## Key models
1. User <br/>
  * username - string, store user name
  * password - string, store encrypt password
  * age - int, store age
  * weight - double, store weight info
  * height - double, store height
  * gender - string, store gender info
  <br> all these info are used to authenticate user or calculate running data. <br/>

2. Running to store and calculate running data <br/>
  * Duration - double, store running duration 
  * distance - double, store distance of each running
  * weight - double, store weight on the running date
  * height - double, height of user, to calculate BMI
  * pace - double, calculated based on duration and distance of each running
  * caloriesburned - double, calculated based on weight, pace and duration of each running
  * BMI - double, calculated based on height and weight

3. RunningLogs to store user info and runing logs of a user, and export running logs report<br/>
  * User - store user info
  * RunninglogList - list of Running

## Data saving and retrieving
RunningLogs will be converted to json and stored to a txt file. When user log in successfully, json will be read from the user txt file and converted to RunningLogs object.

  






