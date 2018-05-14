# mRehab Documentation
### Author: Matthew Stafford
### Date: May 14, 2018

## __Outline__

1. Overview
2. Application Flow 
3. Workout
   1. Model
   2. View
   3. Controller
4. Saving Data
5. Cloud Storage
4. Workout Analysis
7. Different Branches 
6. Quick Fixes
7. Known Issues
_____
## __Overview__ 
The mRehab System is a smartphone application used in research for Stroke Rehabilitation. The system consists of 2 software repos: Data Collection (Smartphone Application) and Data Analysis (Java Project). This is the Data colleciton portion, for the analysis see here [Analyze Data Repo](https://github.com/matt2929/pullS3Data). 
## __Application Flow__ 
![Workout Flow](https://github.com/matt2929/StrokeAppDec2017/blob/master/app/src/main/res/drawable/AppFlow.png)
___
#### Sign-In
If a user does not exist, we need to create a new profile. How a user is set up is dependent upon the branch we use see 'Branches'. The user will have a username which will be used for associating a file to a person see. I've attatched the layout for a persons layout below:
```java
public class User {
    String Name = "000";
    int Age = -1;
    int hand = -1;
    String Goals = "000";
    public User(){
    }
}
```
#### Start Screen
After Signing in the user must either select a workout or the can view their history. 
##### Select Workout
In order to select a workout, the user must select a workout name from the scrolling list, select the hand they will be using and then they are able to begin. The actions will only be able to be performed in the order stated prior as hand selection will not show up untill a workout is selected and start wont be clickable until a hand is selected. 

In addition, on the workout selection screen we take track of the amount of repetitions completed in the last 24 hours (full verion) or how many reps were accomplished out of 3 (baseline & final versions).

//IMAGE: workout selection page
//IMAGE: start screen
##### History
//IMAGE: history page
We provide the users the oppourtunity to view their history, this is given to them via a line graph that will show their repitions completed, speed completed, and accuracy over time. 

The user can specifiy which hand they want to view, what quantitative measurement they want to sort by and which workout the want to view. 


## __Workout__ 
![Workout Flow](https://github.com/matt2929/StrokeAppDec2017/blob/master/app/src/main/res/drawable/workoutOverview.png)
### _Model_
```java
```
### _View_
```java
```
### _Controller_
```java
```
## __Saving Data__
## __Cloud Storage__ 
## __Workout Analysis__ 

![Workout Flow](https://github.com/matt2929/mRehab2018/blob/master/app/src/main/res/drawable/cloudStoragePicture.png)
## __Different Branches__ 
## __Quick Fix__ 
## __Known Issues__ 






