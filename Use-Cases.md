[Login Interface](#login-interface)<br>
[Command Interface](#command-interface)<br>
[Monitor Interface](#monitor-interface)<br>
[Patient Face Interface](#patient-face-interface)<br>

|Exception Number |Description |
|----------------|-------------|
|1  |There was a connection error between devices|
|2  |The number entered was out of the possible range|
|3  |Device type has already been selected on another connected device|

## Login Interface 
Use Case 1:

US 01.01.01 As a user, I am able to view nearby devices connected to the WiFi or broadcasting on BlueTooth.

|Use Case Name   |View Nearby Devices|
|--------------------|----------------------------------|
|Description:   ||
|Participating Actors   |Instructor|
|Preconditions  ||
|Execution Path ||
|Exception Path ||
|Test Description   |TODO|
|Test Source    |TODO|

Use Case 2:

US 01.02.01 As a user, I am able to select which device interface I want to use from the login menu (i.e, Command, Monitor, or Patient Face).

|Use Case Name   |Select Device Interface|
|--------------------|----------------------------------|
|Description:   ||
|Participating Actors   |Instructor|
|Preconditions  ||
|Execution Path ||
|Exception Path ||
|Test Description   |TODO|
|Test Source    |TODO|

Use Case 3:

US 01.02.01 As a user, I can see which devices interfaces (Command, Monitor, or Patient Face) other nearby devices that I am currently connected too are currently viewing (e.g., a nearby Ipad you are connected with over BlueTooth is currently on the Command Interface, and you are notified of this on the menu).

|Use Case Name   | Current Nearby Interfaces|
|--------------------|----------------------------------|
|Description:   ||
|Participating Actors   |Instructor|
|Preconditions  ||
|Execution Path ||
|Exception Path ||
|Test Description   |TODO|
|Test Source    |TODO|

## Command Interface

|Use Case #1   |Adjusting Temperature|
|--------------------|----------------------------------|
|Description:   |Adjusting the temperature displayed on the patient's monitor|
|Participating Actors   |Instructor|
|Preconditions  |Temperature is already active on an admissible value|
|Execution Path |<ol><li>App shows the current temperature</li><li>Instructor taps on the temperature</li><<li>Instructor enters the desired temperature in degrees</li><li>Temperature on instructor device updates to show new value</li><li>A message confirming the success of the change on the patient's monitor is displayed</li><li>The new temperature is displayed on the patient's monitor</li></ol>|
|Exception Path |Exception #1, #2|
|Test Description   |TODO|
|Test Source    |TODO|


<br>


|Use Case #2   |AdjustingHeartRate|
|--------------------|----------------------------------|
|Description:   |Adjusting the heart-rate displayed on the monitor from the control|
|Participating Actors   |Instructor|
|Preconditions  |Heart rate is at a current state and rate|
|Execution Path |<ol><li>App shows the current heart rate and state</li><li>Instructor taps on the heart rate control</li><<li>Instructor enters the desired beats per minute</li><li>Heart rate on instructor device updates to show new value</li><li>A message confirming the success of the change on the patient monitor is displayed</li><li>The new frequency is displayed on the patient's monitor</li></ol>|
|Exception Path |Exception #1|
|Test Description   |TODO|
|Test Source    |TODO|

<br>

|Use Case #3    |Adjusting Blood Pressure|
|--------------------|----------------------------------|
|Description:   |Adjusting the blood pressure displayed on the monitor from the control|
|Participating Actors   |Instructor|
|Preconditions  |Blood pressure is at a current systolic and disystolic pressure|
|Execution Path |<ol><li>App shows the current blood pressure values</li><li>Instructor taps on the blood pressure</li><li>Instrcutor selects systolic or disystolic pressure to adjust</li><li>Instructor enters the desired pressure</li><li>Blood pressure on instructor device updates to show new value</li><li>A message confirming the success of the change on the patient monitor is displayed</li><li>The new blood pressure is displayed patient's monitor</li></ol>|
|Exception Path |Exception #1|
|Test Description   |TODO|
|Test Source    |TODO|

<br>

|Use Case #4      |Toggling breathing status|
|--------------------|----------------------------------|
|Description:   |Switching between patient breathing and non-breathing|
|Participating Actors   |Instructor|
|Preconditions  |Breathing is either toggled on or off|
|Execution Path |<ol><li>Instructor presses on the breathing status button</li><li>The breathing status has switched on control device</li><li>A message confirming the breathing status has changed on the patient's monitor is displayed</li><li>The breathing status has switched on the patient's monitor</li></ol>|
|Exception Path |Exception #1|
|Test Description   |TODO|
|Test Source    |TODO|

<br>

|Use Case #5      |Adjust heart beat waveform|
|--------------------|----------------------------------|
|Description:   |Switches between a selection of different heartbeat waveforms|
|Participating Actors   |Instructor|
|Preconditions  |The heartrate is already carrying out a selected waveform pattern|
|Execution Path |<ol><li>Instructor presses on the heart rate selection button</li><li>A menu of the available waveforms is displayed</li><li>The instructor selects the desired waveform</li><li>A message is displayed showing that the change in waveform was successful</li><li>The patient's monitor is now showing the new waveform for the heart beat</li></ol>|
|Exception Path |Exception #1|
|Test Description   |TODO|
|Test Source    |TODO|

<br>

|Use Case #6      |Connecting Devices|
|--------------------|----------------------------------|
|Description:   |Instructor |
|Participating Actors   |Instructor|
|Preconditions  |Application has been started on one or more devices|
|Execution Path |<ol><li>Instructor has opened the app and is at the login screen</li><li>Instructor presses the "Find" button</li><li>A list of available devices are displayed</li><li>The device will connect with the available devices</li><li>A check mark will be displayed next to the devices when they are connected</li><li>A message will be displayed once all the devices are connect successfully</li></ol>|
|Exception Path |Exception #1|
|Test Description   |TODO|
|Test Source    |TODO|

<br>

|Use Case #6      |Setting device purpose|
|--------------------|----------------------------------|
|Description:   |Choosing if the device will be a vital monitor, facial monitor, or master device|
|Participating Actors   |Instructor|
|Preconditions  |The application has been started and connected the other devices|
|Execution Path |<ol><li>Instructor will press the button of the role this device will be enacting</li><li>The device will display the corresponding screen</li><li>A message will display that the current role is successfully connected</li></ol>|
|Exception Path |Exception #1, #3|
|Test Description   |TODO|
|Test Source    |TODO|

<br>

|Use Case #7    |Changing facial expression|
|--------------------|----------------------------------|
|Description:   |Changing the displayed facial expression on the simulated patient|
|Participating Actors   |Instructor|
|Preconditions  |There is currently a facial expression being displayed displayed|
|Execution Path |<ol><li>Instructor will press the face control button</li><li>The instructor will select the desired face from the list of available choices</li><li>A message will be displayed that the face has been successfully been displayed on the simulation</li><li>The face simulation monitor will now display the selected face</li></ol>|
|Exception Path |Exception #1|
|Test Description   |TODO|
|Test Source    |TODO|

<br>

|Use Case #8    |Changing compressions status|
|--------------------|----------------------------------|
|Description:   |Changing the displayed status of compressions|
|Participating Actors   |Instructor|
|Preconditions  |There is a current status of the compressions already active|
|Execution Path |<ol><li>The instructor presses on the current status of the compression</li><li>The application will display a confirmation to switch the status to on/off</li><li>A message will be displayed that the compression status has successfully been changed</li></ol>|
|Exception Path |Exception #1|
|Test Description   |TODO|
|Test Source    |TODO|

<br>
