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
The mRehab System is a smartphone application used in research for Stroke Rehabilitation. The system consists of 2 software repos: Data Collection (Smartphone Application) and Data Analysis (Java Project). This is the Data collection portion, for the analysis see here [Analyze Data Repo](https://github.com/matt2929/pullS3Data). 
## __Application Flow__ 
![Workout Flow](https://github.com/matt2929/StrokeAppDec2017/blob/master/app/src/main/res/drawable/AppFlow.png)
___
#### Sign-In
If a user does not exist, we need to create a new profile. How a user is set up is dependent upon the branch we use see 'Branches'. The user will have a username which will be used for associating a file with a person see. I've attached the layout for a person layout below:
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
In order to select a workout, the user must select a workout name from the scrolling list, select the hand they will be using and then they are able to begin. The actions will only be able to be performed in the order stated prior as hand selection will not show up until a workout is selected and start won't be clickable until a hand is selected. 

The list is created with App/java/com.example.matt2929.strokeappdec2017/SaveAndLoadData/WorkoutSelectAdapter.java
```java
	@Override
	public View getView(int position, View convertView, ViewGroup parent) {
		WorkoutSelectData workoutSelectData = getItem(position);
		if (convertView == null) {
			convertView = LayoutInflater.from(getContext()).inflate(R.layout.row_item, parent, false);
		}
		convertView.setMinimumHeight(minHeight);
		convertView.setPadding(0, padding, 0, padding);
		TextView activityName = convertView.findViewById(R.id.rowItemActivityName);
		TextView activityCount = convertView.findViewById(R.id.rowItemActivityComplete);
		ImageView imageView = convertView.findViewById(R.id.iconView);
		imageView.setImageResource(workoutSelectData.getResID());
		activityName.setText(workoutSelectData.getWorkoutName());
		activityName.setTextColor(Color.BLACK);
		activityName.setBackgroundColor(workoutSelectData.getColor());
		activityCount.setTextColor(Color.BLACK);
		activityCount.setText("" + workoutSelectData.getActivityCount());
		activityCount.setTextSize(textSize);
		activityName.setTextSize(textSize);
		activityName.setShadowLayer(5, 5, 5, Color.LTGRAY);
		return convertView;
	}
```
In addition, on the workout selection screen we take track of the number of repetitions completed in the last 24 hours (full version) or how many reps were accomplished out of 3 (baseline & final versions).

![aaaaa](https://github.com/matt2929/rehab_pics/blob/master/pics/workout_selection.png)

![aaa](https://github.com/matt2929/rehab_pics/blob/master/pics/pre-workout.png)

##### History
![a](https://github.com/matt2929/rehab_pics/blob/master/pics/graph.png)

We provide the users with the opportunity to view their history, this is given to them via a line graph that will show their repetitions completed, speed completed, and accuracy over time. 

The user can specify which hand they want to view, what quantitative measurement they want to sort by and which workout they want to view. 
##### Post Workout
I will in the next section describe the workout phase in detail. After a workout completes, the user is how they did in terms of accuracy/smoothness, length of time, and a number of repetitions in comparison to last time. This lets users compare their workout to the last. If one of these components is as good or better then last time the icon will flash green and a Ta-Da sound effect will play. 
![aa](https://github.com/matt2929/rehab_pics/blob/master/pics/post_workout.png)

## __Workout__ 
![Workout Flow](https://github.com/matt2929/StrokeAppDec2017/blob/master/app/src/main/res/drawable/workoutOverview.png)
### _Model_
A workout is setup in java/workouts/WorkoutAbstract.java

```java
public abstract class WorkoutAbstract {
	boolean workoutComplete = false;
	Long lastActivity = System.currentTimeMillis();
	WorkoutScore workoutScore;
	float[] outputData;
	String[] outputStrings;
	boolean WorkoutInProgress = false;
	SpeechTrigger speechTrigger;
	OutputWorkoutData outputWorkoutData;
	OutputWorkoutStrings outputWorkoutStrings;
	SFXPlayer sfxPlayer;
	float[] dataLast = null;
	AverageValue[] AverageValues;
	float[] AverageDataValue;
	Integer reps = 10;
	String Name = "";
	EndRepTrigger endRepTrigger;

	public void Workout(String Name, Integer reps, SpeechTrigger speechTrigger, EndRepTrigger endRepTrigger, SFXPlayer sfxPlayer, OutputWorkoutData outputWorkoutData, OutputWorkoutStrings outputWorkoutStrings) {
		this.Name = Name;
		this.reps = reps;
		this.speechTrigger = speechTrigger;
		this.outputWorkoutData = outputWorkoutData;
		this.outputWorkoutStrings = outputWorkoutStrings;
		this.sfxPlayer = sfxPlayer;
		this.endRepTrigger = endRepTrigger;
	}

	public void StartWorkout() {
		WorkoutInProgress = true;
		lastActivity = System.currentTimeMillis();
	}

	public boolean isWorkoutComplete() {
		return workoutComplete;
	}

	public WorkoutScore getScore() {
		return new WorkoutScore("Null", -1);
	}

	public void outputData(float[] f) {
		outputWorkoutData.getData(f);
	}

	public void outputStrings(String[] s) {
		outputWorkoutStrings.getStrings(s);
	}

	public String getName() {
		return Name;
	}

	public Integer getReps() {
		return reps;
	}

}
```

If we want to make a new workout we either extend SensorWorkoutAbstract or TouchWorkoutAbstract I'll deconstruct to workout definitions below. the first is:
* ___Phone Number___

In WO_PhoneNumber.java we start by extending 

```java
	public WO_PhoneNumber(String Name, Integer reps, ArrayList<View> views, EndRepTrigger endRepTrigger, SpeechTrigger speechTrigger, SFXPlayer sfxPlayer, OutputWorkoutData outputWorkoutData, OutputWorkoutStrings outputWorkoutStrings) {
		super.TouchWorkout(Name, reps, views, endRepTrigger, speechTrigger, sfxPlayer, outputWorkoutData, outputWorkoutStrings);
		for (int i = 2; i < views.size(); i++) {
			buttons.add((Button) views.get(i));
		}
		whatToType = (TextView) views.get(0);
		whatTyped = (TextView) views.get(1);
		newLevel();
		for (Button b : buttons) {
			b.setOnClickListener(new View.OnClickListener() {
				@Override
				public void onClick(View view) {
					phoneNumberButton((Button) view);
				}
			});
		}
	}
```
This is a phone number activity where the user types in phone numbers as quickly and accurately as possible.  

We start by assigning the view we passed through the constructor. In order to abstract the call, we pass an array of views through the constructor. We need to know the order we pass things through so we assign it appropriately. 
 
```java
@Override
	public boolean TouchIn(float x, float y, MotionEvent me) {
		for (Button button : buttons) {
			if (x >= button.getLeft() && x < button.getRight()) {
				if (y > button.getTop() && y < button.getBottom()) {
					return true;
				}
			}
		}

		return false;
	}
```
One method we need to complete is TouchIn, whenever we have a touch workout we a responsible for saying whether a touch is good or bad. Good - it occoured at a time appropriate to the workout and it hit the appropriate view. Bad - you touched at the wrong time or you touched a view that was not valid to click.

```java
	@Override
	public void Update() {
		super.Update();
		if (inCooldown) {
			if (Math.abs(coolDown - System.currentTimeMillis()) > delayTime) {
				inCooldown = false;
				newLevel();
			} else {
				whatToType.setText("Cool Down");
				whatTyped.setText("" + (((delayTime - (Math.abs(coolDown - System.currentTimeMillis()))) / 1000) + 1));
			}
		}
	}
```
Update is hooked up to a clock that is called every 55ms, when this is called we check to see if we are in a cool down.
Cool down - after typing in number wait 5 seconds
If not in a cooldown, we dont need to update any specific views so we do nohting.
```java
	public void phoneNumberButton(Button b) {
		if (!inCooldown && canTouch) {
			String numS = b.getText().toString();
			int number = Integer.valueOf((numS));
			for (int i = 0; i < phoneNumberProg.length; i++) {
				if (phoneNumberProg[i] == false) {
					if (phoneNumber[i] == number) {
						phoneNumberProg[i] = true;
						quickChange(b, Color.GREEN);
						//sfxPlayer.loadAndPlay(R.raw.beep);
						whatTyped.setText(whatTyped.getText().toString() + numS);
						if (i == 9) {
							completed++;
							endRepTrigger.endRep();
							if (completed == reps) {
								workoutComplete = true;
							} else {
								coolDown();
							}
						}
						break;
					} else {
						quickChange(b, Color.RED);
						incorrect++;
						break;
					}
				}
			}
		}
	}
```
When a button is set up we do this click listener above.  We check if the number typed is the next one required. If its correct we show a green blink, then we check if all the numbers were clicked (the phone number is complete).  If they are done typing, we need to know if they finished how many reps they set. If the workouts complete we need to call:
```java
endRepTrigger.endRep();							
```
We want to check the length of a rep so call the above, we call this upon finishing a phone number. 

```java
workoutComplete = true;						
```
If the user finishes the workout we only have to set workoutComplete to true and the workout ends. 

```java
private void coolDown() {
		inCooldown = true;
		coolDown = System.currentTimeMillis();
		speechTrigger.speak("phone number complete, starting rep " + (completed + 1) + ". ");
	}
```

* ___Horizontal Bowl___
```java
	@Override
	public void SensorDataIn(float[] data) {
		super.SensorDataIn(data);
		int sensorChoice = 1;
		if (Name.contains("Bowl")) {
			sensorChoice = 0;
		}
		if (WorkoutInProgress) {
			if (savingJerk) {
				jerkScoreCalculation.AccelerationIn(data);
			}
			if (AverageDataValue[sensorChoice] > thresehold) {
				if (savingJerk == false) {
					savingJerk = true;
				}
				moving = true;
				belowThresholdCount = 0;
			}
			if (AverageDataValue[sensorChoice] < thresehold) {
				belowThresholdCount++;
				if (belowThresholdCount > belowThresholdMax) {
					if (moving == true) {
						savingJerk = false;
						jerkScoreCalculation.CalculateJerkSingle(5);
						pickUpCount++;
						outputStrings(new String[]{"" + pickUpCount});
						endRepTrigger.endRep();
						speechTrigger.speak("" + pickUpCount);
						if (pickUpCount / reps == .5) {
							speechTrigger.speak(".Half Way");

						}
						if (pickUpCount == reps) {
							workoutComplete = true;
						}
					}
					moving = false;
				}
			}
		}
	}
```
First we set the sensor choice to 1; X axis = 0, Y axis = 1, Z axis = 2. 
This means all of our pickups are measured using the y-axis. However, if the name of the workout contains bowl we need to use the x-axis as the phone is rotated 90º.

We need to save sensor data in order calculate the jerk score. However, since we have a period of time where the Text-2-Speech needs to give directions we cannot record data then. That's why we have savingJerk boolean it is used as an access to save acceleration data. 

After saving jerk data we have our code to check if the user has picked up the cup. 
* If the acceleration breaks some threshold then we consider the object moving
* Once the threshold falls below the threshold again we begin a count. 
*once the count hits below 
### _View_

This is the view abstraction we use to draw custom views we
```java
public abstract class WorkoutViewAbstract extends RelativeLayout {
    float[] data = null;
    String[] strings = null;

    public WorkoutViewAbstract(Context context) {
        super(context);
    }

    public WorkoutViewAbstract(Context context, @Nullable AttributeSet attrs) {
        super(context, attrs);
    }

    public WorkoutViewAbstract(Context context, @Nullable AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
    }

    public WorkoutViewAbstract(Context context, @Nullable AttributeSet attrs, int defStyleAttr, int defStyleRes) {
        super(context, attrs, defStyleAttr, defStyleRes);
    }


    public void dataIn(float[] f) {
        data = f;
    }

    public void stringIn(String[] s) {
        strings = s;
    }

}
```
### Transmiting values to view

DataIn - is a function that is a method of passing floats to the view. I use it to pass touch value through, for example, x and y coordinate. 

stringIn - is a function that is a method of passing strings to the view. I use this to make phone number appear on the screen. 


### _Controller_
The controller is the largest and most complex piece of code. It ensures the workout starts, it handles that text-to-speech is delivered, it declares the appropriate views & models, transmits data from the model to view, saves data upon completion.

These are managed by SensorWorkoutRunner.java and TouchWorkoutRunner.java


```java
```
## __Saving Data__
Saving data in JSON form is done by SaveWorkoutJSON

Saving data in CSV form is done by SaveTouchAndSensor

## __Cloud Storage__ 
![cloud](https://github.com/matt2929/rehab_pics/blob/master/pics/saving_workout.png)


for cloud storage, we used AWS S3 I explain how to use this in this repo :TODO: link aws s3 repo.
🍔 
## __Workout Analysis__ 
To analyze the workout upon the completion of a rep we measure either the Jerk Score or Zero Crossing or Touch correct hits count. 

Jerk Score is analyzed in utilities/JerkScoreCalculation.java

[https://github.com/matt2929/mRehab2018/blob/master/app/src/main/java/com/example/matt2929/strokeappdec2017/Utilities/JerkScoreCalculation.java](Jerk Score Algorithm)

Touch accuracy is done in the workout by phone a quick touch.
![Workout Flow](https://github.com/matt2929/mRehab2018/blob/master/app/src/main/res/drawable/cloudStoragePicture.png)
## __Different Branches__ 
* We have three 6 branches 
* Full version - all workouts
* Baseline - 3 workouts with limits put on the number of workouts that can be done in a week
* Final Version - A copy of baseline with a different naming convention this is done after full version to compare with baseline. 
* High Visibility - There is 3 high visibilities; one full version, baseline, and final. Use this for subjects with poor eyesight. 
## __Quick Fix__ 

* __If the data is not appearing on the cloud...__
* The data is also in the Downloads folder there are two folders rehabrevamped and rehaballworkouts this contains the CSV and JSON files respectively.

***NOTE*** YOU WON'T SEE THE FILES UNTIL THE PHONE IS RESTARTED. 

* Sounds are not playing and the app is not finishing...
* The app needs to be closed and reopened and in addition if this does not work restart the phone completely.  

* __If you want to sign out a user...__

* Go to screen with all applications on the phone (main page bottom button to get there). Locate 'mRehab application' its is a purple circle with white 'M'. Hold your finer on the logo, the icon will shake and the top of the screen will show 'App Info'. Drag the icon into 'App Info', locate the button that says 'clear data' and the one that says 'clear cache'. Click both and the user is deleted. This wont delete locally saved files for workout, they can still be recovered with the above instructions.  


## __Known Issues__ 

1. Playing SFX too close to each other will cause speech to crash and the app is unable to finish. This is apparent in phone number mostly, therefore it was removed and replaced with color blinking. 

2. No way to recover data not uploaded to the cloud, therefore it needs to be pulled of the phone (see quick fix above 'the data is not uploading to the cloud').

3. Having no data saved causes history page to crash

4. no way to delete a user must delete app data




