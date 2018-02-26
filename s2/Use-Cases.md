[Login Interface](#login-interface)<br>
[Command Interface](#command-interface)<br>
[Monitor Interface](#monitor-interface)<br>
[Patient Face Interface](#patient-face-interface)<br>

|Exception Number |Description |
|----------------|-------------|
|1  |There was a connection error between devices|
|2  |The number entered was out of the possible range|
|3  |Device type has already been selected on another connected device|

|Test type |Description |
|----------------|-------------|
|On device  |The testing will be done manually on a device running the app|
|Unit tested |Testing will be run through JEST (JS unit testing) and TravisCI|
|UI tested |UI Testing done through the MSAppCenter|

## Login Interface
Use Case 1:

US 01.01.01 As a participant/instructor, I am able to view nearby devices connected to the network that are on the application, and pair with these devices.

|Use Case Name   |View Nearby Devices and Connect|
|--------------------|----------------------------------|
|Description:   |Participants/Instructors can view other nearby devices connected on the network and running the application, and can connect with these other devices.|
|Participating Actors   |Instructor|
|Preconditions  |Application has been started on one or more devices that are connected to the network|
|Execution Path |<ol><li>Instructor has opened the app and is at the login screen</li><li>Instructor presses the "Find" button</li><li>A list of available devices are displayed</li><li>The device will connect with the available devices</li><li>A check mark will be displayed next to the devices when they are connected</li><li>A message will be displayed once all the devices are connect successfully</li></ol>|
|Exception Path |Exception #1|
|Test Description   |Using the provided UI attempt to find and connect to a nearby device|
|Test Source    |On device|
|**Priority** | MVP (Must do)|
| Issue | [#13](https://github.com/MockCode/MockCode/issues/13) |

Use Case 2:

US 01.02.01 As a participant/instructor, I am able to view nearby devices broadcasting on Bluetooth that are on the application, and pair with these devices.

|Use Case Name   |View Nearby Devices and Connect (**Bluetooth**)|
|--------------------|----------------------------------|
|Description:   |Participants/Instructors can view other nearby devices that are broadcasting on Bluetooth and are running the application, and can connect with these other devices.|
|Participating Actors   |Instructor|
|Preconditions  |Application has been started on one or more devices that are broadcasting on Bluetooth|
|Execution Path |<ol><li>Instructor has opened the app and is at the login screen</li><li>Instructor presses the "Find" button</li><li>A list of available devices are displayed</li><li>The device will connect with the available devices</li><li>A check mark will be displayed next to the devices when they are connected</li><li>A message will be displayed once all the devices are connect successfully</li></ol>|
|Exception Path |Exception #1|
|Test Description   |Using the provided UI attempt to find and connect to a nearby device using bluetooth|
|Test Source    |On device|
|**Priority** | Low (can do)|
| Issue | [#17](https://github.com/MockCode/MockCode/issues/17) |

Use Case 3:

US 01.03.01 As a participant/instructor, I am able to select which device interface I want to use from the login menu (i.e, Command, Monitor, or Patient Face).

|Use Case Name   |Select Device Interface|
|--------------------|----------------------------------|
|Description:   |Choose which interface the device will serve. It can be either a Command, Monitor, or Patient Face.|
|Participating Actors |Instructor|
|Preconditions  | The application has been started.|
|Execution Path |<ol><li>Instructor will press the button of the role this device will be enacting</li><li>The device will display the corresponding screen</li><li>A message will display that the current role is successfully connected</li></ol>|
|Exception Path |Exception #1, #3|
|Test Description   |The MSAppCenter will progress through the UI and confirm the ability to select a mode|
|Test Source    |UI tested|
|**Priority** | MVP (Must do) |
| Issue | [#14](https://github.com/MockCode/MockCode/issues/14) |

Use Case 4:

US 01.04.01 As a participant/instructor, I can see which devices interfaces (Command, Monitor, or Patient Face) other nearby devices that I am currently connected too are currently viewing (e.g., a nearby Ipad you are connected with over BlueTooth is currently on the Command Interface, and you are notified of this on the menu).

|Use Case Name   | Current Nearby Interfaces|
|--------------------|----------------------------------|
|Description:   |A list is shown of the different device interfaces. An indicator shows whether a certain interface is currently attended by a nearby connected device, or the current device.|
|Participating Actors   |Instructor|
|Preconditions  |The application has been started and is on the Login/Main Menu interface. Other devices are nearby and connected with the current device.|
|Execution Path |<ol><li>One of the other devices selects a device interface</li><li>A check mark indicator appears on the current device under the list of device interfaces for the corresponding device interface selected by the other device</li></ol>|
|Exception Path ||
|Test Description   |Manually check that the other connected devices are correctly displaying which interface they are viewing|
|Test Source    |On device|
|**Priority** | Medium (Should do) |
| Issue | [#15](https://github.com/MockCode/MockCode/issues/15) |

## Command Interface

Use Case 5:

US 02.01.01 As an instructor I want to be able to change simulation parameters: heart rate, O2 saturation, CO2 saturation, and blood pressure using sliders on the interface.

|Use Case Name  |Adjusting Heart Rate|
|--------------------|----------------------------------|
|Description:   |Adjusting the heart-rate displayed on the monitor from the control.|
|Participating Actors   |Instructor|
|Preconditions  |Heart rate is at a current state and rate|
|Execution Path |<ol><li>App shows the current heart rate and state</li><li>Instructor taps on the heart rate control</li><<li>Instructor enters the desired beats per minute</li><li>Heart rate on instructor device updates to show new value</li><li>A message confirming the success of the change on the patient monitor is displayed</li><li>The new frequency is displayed on the patient's monitor</li></ol>|
|Exception Path |Exception #1|
|Test Description   |Tested using a test-reducer for a unit test, or manually tested using two devices confirming changes are being sent|
|Test Source    |Unit tested, On device(currently implemented)|
|**Priority** | MVP (Must do)|
| Issue | [#16](https://github.com/MockCode/MockCode/issues/16) |

Use Case 6:

US 02.01.01 As an instructor I want to be able to change simulation parameters: heart rate, O2 saturation, CO2 saturation, and blood pressure using sliders on the interface.

|Use Case Name |Adjusting Blood Pressure|
|--------------------|----------------------------------|
|Description:   |Adjusting the blood pressure displayed on the monitor from the control.|
|Participating Actors   |Instructor|
|Preconditions  |Blood pressure is at a current systolic and disystolic pressure|
|Execution Path |<ol><li>App shows the current blood pressure values</li><li>Instructor taps on the blood pressure</li><li>Instrcutor selects systolic or disystolic pressure to adjust</li><li>Instructor enters the desired pressure</li><li>Blood pressure on instructor device updates to show new value</li><li>A message confirming the success of the change on the patient monitor is displayed</li><li>The new blood pressure is displayed patient's monitor</li></ol>|
|Exception Path |Exception #1|
|Test Description   |Tested using a test-reducer for a unit test, or manually tested using two devices confirming changes are being sent|
|Test Source    |Unit tested, On device(currently implemented)|
|**Priority** | MVP (Must do)|
| Issue | [#18](https://github.com/MockCode/MockCode/issues/18) |

Use Case 7:

|Use Case Name |Toggling Breathing Status|
|--------------------|----------------------------------|
|Description:   |Switching between patient breathing and non-breathing.|
|Participating Actors   |Instructor|
|Preconditions  |Breathing is either toggled on or off|
|Execution Path |<ol><li>Instructor presses on the breathing status button</li><li>The breathing status has switched on control device</li><li>A message confirming the breathing status has changed on the patient's monitor is displayed</li><li>The breathing status has switched on the patient's monitor</li></ol>|
|Exception Path |Exception #1|
|Test Description   |Tested using a test-reducer for a unit test, or manually tested using two devices confirming status changes are occurring|
|Test Source    |Unit tesed, On device(currently implemented)|
|**Priority** | Low (could do) |
| Issue | [#19](https://github.com/MockCode/MockCode/issues/19) |

Use case 8:

US 02.03.01 As an instructor I want to be able to control the specific heart rhythm (i.e. Normal Sinus Rhythm (NSR), Ventricular Tachycardia (VT), Ventricular Fibrillation (VF), etc.), and have this output to the Monitor and Patient Face interfaces.

|Use Case Name |Adjust Heartbeat Wave Form|
|--------------------|----------------------------------|
|Description:   |Switches between a selection of different heartbeat waveforms.|
|Participating Actors   |Instructor|
|Preconditions  |The heartrate is already carrying out a selected waveform pattern|
|Execution Path |<ol><li>Instructor presses on the heart rate selection button</li><li>A menu of the available waveforms is displayed</li><li>The instructor selects the desired waveform</li><li>A message is displayed showing that the change in waveform was successful</li><li>The patient's monitor is now showing the new waveform for the heart beat</li></ol>|
|Exception Path |Exception #1|
|Test Description   |Tested using a test-reducer for a unit test, or manually tested using two devices confirming changes are being sent|
|Test Source    |Unit tested, On device|
|**Priority** | Medium (should do) |
| Issue | [#21](https://github.com/MockCode/MockCode/issues/21) |

Use Case 9:

US 02.04.01 As an instructor I want to be able to change the face displayed on the
patient-face screen based on LOC (level of consciousness), colour (e.g., normal or mottled/dead), and breathing (e.g., normal or hypoventilation/gasps).

|Use Case Name |Changing Facial Expression|
|--------------------|----------------------------------|
|Participating Actors   |Instructor|
|Description:   |Changing the displayed facial expression on the simulated patient.|
|Preconditions  |There is currently a facial expression being displayed displayed|
|Execution Path |<ol><li>Instructor will press the face control button</li><li>The instructor will select the desired face from the list of available choices</li><li>A message will be displayed that the face has been successfully been displayed on the simulation</li><li>The face simulation monitor will now display the selected face</li></ol>|
|Exception Path |Exception #1|
|Test Description   |Manually tested using two devices to confirm the changes are occurring|
|Test Source    |On device|
|**Priority** | MVP (Must do)|
| Issue | [#23](https://github.com/MockCode/MockCode/issues/23) |

Use Case 10:

US 02.02.01 As an instructor I can enable/disable a setting showing either "Compressions in-progress", or "Compressions paused" in the interface.

|Use Case Name |Changing Compressions Status|
|--------------------|----------------------------------|
|Description:   |Changing the displayed status of compressions|
|Participating Actors   |Instructor|
|Preconditions  |There is a current status of the compressions already active.|
|Execution Path |<ol><li>The instructor presses on the current status of the compression</li><li>The application will display a confirmation to switch the status to on/off</li><li>A message will be displayed that the compression status has successfully been changed</li></ol>|
|Exception Path |Exception #1|
|Test Description   |A Jest unit test will confirm that the changes are occurring|
|Test Source    |Unit tested|
|**Priority** | Medium (should do)|
| Issue | [#24](https://github.com/MockCode/MockCode/issues/24) |

## Monitor Interface
Use Case 11:

US 03.01.01 As a participant I can observe O2 saturation, CO2 saturation, blood pressure, and heart rate on the monitor interface (shows both numerical and/or graphical rhythm visual), and also hear the audible tone corresponding to the heart rate and O2 saturation values.

|Use Case Name | Observe/Hear Simulation Parameters |
|--------------------|----------------------------------|
|Description:   |Participants should be able to observe changes made by the command interface to O<sub>2</sub> saturation, CO<sub>2</sub> saturation, blood pressure, and heart rate on the monitor interface. As well, there should be audible tones corresponding to the heart rate and O<sub>2</sub> saturation values.|
|Participating Actors   |Participant|
|Preconditions  |Another nearby device is connected with this device and is acting as the Command interface. The current device is on the Monitor interface|
|Execution Path |<ol><li>The Command device has enabled some simulation parameters (i.e, heart rate, etc.) and has set there values to something.</li><li>The Monitor device can currently see the output of these set parameters on their device.</li><li>The Command device makes a change to one of it's currently set simulation parameters</li><li>The Monitor device sees a real-time update of these changes to the corresponding parameters (e.g., heart rate rhythm)</li></ol>|
|Exception Path ||
|Test Description   |Manually tested by using the monitor interface and confirming all the desired functionality is working|
|Test Source    |On device|
|**Priority** | MVP (must do)|
| Issue | [#25](https://github.com/MockCode/MockCode/issues/25) |

## Patient Face Interface
Use Case 12:

US 04.01.01 As a participant I can observe the simulated facial expression on the face monitor, as well as hear corresponding audio (LOC, colour, and breathing).

|Use Case Name | Observe Patient Face |
|--------------------|----------------------------------|
|Description:   | Participants should be able to observe the simulated facial expression on the Patient Face device, and hear (e.g., heart rate) that are corresponding to the Command device simulation parameters. |
|Participating Actors   |Participant|
|Preconditions  |A command device that is nearby and connected to the monitor device has already set some simulation parameters on its device.|
|Execution Path |<ol><li>The command device makes a change in simulation parameters which changes the patient face and/or audio of patient</li><li>The Patient Face device observes these changes in face and/or audio.</li></ol>|
|Exception Path ||
|Test Description   |Manually tested by using the patient face interface and confirming all the desired functionality is working|
|Test Source    |On device|
|**Priority** | MVP (must do)|
| Issue | [#26](https://github.com/MockCode/MockCode/issues/26) |
