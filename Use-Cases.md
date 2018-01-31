
|Use Case Name       |AdjustingTemperature|
|--------------------|----------------------------------|
|Participating Actors|Instructor|
|Goal                |To adjust the temperature displayed on the participants monitor|
|Trigger             |Taps on temperature control|
|Execution Path| <ol><li>App shows the current temperature</li><li>Instructor taps on the temperature control</li><li>There is a numberpad pop-up that appears</li><li>Instructor enters the desired temperature value and submits</li><li>Temperature on instructor device updates to show new value</li><li>A message confirming the success of the change on the patient monitor is displayed</li><li>The new temperature is showing on the patient's monitor</li></ul>|
|Preconditions       |Temperature is displaying a current number|
|Postconditions      |Temperature is displaying the new desired number.|
|Exceptions          |Invalid number, Out of range|


<br>

|Use Case Name       |AdjustingHeartRate|
|--------------------|----------------------------------|
|Participating Actors|Instructor|
|Goal                |To adjust the displayed heart rate on the participants monitor|
|Trigger             |Taps on heart rate control|
|Preconditions       |Heart rate is at a current state and rate|
|Postconditions      |Heart rate is at a potentially new state and rate|
|Exceptions          |Invalid number, Number out of range|


<br>


|Use Case #1     |AdjustingHeartRate|
|--------------------|----------------------------------|
|Description:   |Adjusting the heart-rate displayed on the monitor from the control|
|Participating Actors   |Instructor|
|Preconditions  |Heart rate is at a current state and rate|
|Execution Path |<ol><li>App shows the current heart rate and state</li><li>Instructor taps on the heart rate control</li><li>Instrcutor selects from a set of waveforms reflecting different states of the heart</li><li>Instructor enters the desired beats per minute</li><li>Heart rate on instructor device updates to show new value</li><li>A message confirming the success of the change on the patient monitor is displayed</li><li>A new waveform and frequency is displayed on the patient's monitor</li></ol>|
|Exception Path |Exception #1|
|Test Description   |???|
|Test Source    |link to test when it's developed|

<br>

|Use Case #2    |Adjusting Blood Pressure|
|--------------------|----------------------------------|
|Description:   |Adjusting the blood pressure displayed on the monitor from the control|
|Participating Actors   |Instructor|
|Preconditions  |Blood pressure is at a current systolic and disystolic pressure|
|Execution Path |<ol><li>App shows the current blood pressure values</li><li>Instructor taps on the blood pressure</li><li>Instrcutor selects systolic or disystolic pressure to adjust</li><li>Instructor enters the desired pressure</li><li>Blood pressure on instructor device updates to show new value</li><li>A message confirming the success of the change on the patient monitor is displayed</li><li>The new blood pressure is displayed patient's monitor</li></ol>|
|Exception Path |Exception #1|
|Test Description   |???|
|Test Source    |link to test when it's developed|

<br>

|Use Case #3      |Toggling breathing status|
|--------------------|----------------------------------|
|Description:   |Switching between patient breathing and non-breathing|
|Participating Actors   |Instructor|
|Preconditions  |Breathing is either toggled on or off|
|Execution Path |<ol><li>Instructor presses on the breathing status button</li><li>The breathing status has switched</li><li>A message confirming the breathing status has changed on the patient's monitor is displayed</li><li>The breathing status has switched on the patient's monitor</li></ol>|
|Exception Path |Exception #1|
|Test Description   |???|
|Test Source    |link to test when it's developed|

<br>