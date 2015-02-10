This page describes the functionality of the GripMMI graphical interface. Each item below describes one of the screen regions labelled in blue on the graphical display window.

* **Frontal (XY)** Movement of the manipulandum viewed from in front of the subject.
* **Sagital (ZY)** Movement of the manipulandum viewed from the right side of the subject.
* **CoP** Plot of center-of-pressure on the manipulandum. Pink and sky-blue squares show history of CoP within the time window defined by the scroll bar and time-span slider. Blue and red circles show the live CoP, if currently available. 

* **Data Display** Controls in this section determine the real-time data that is being displayed at any moment. The slider at the left determines the time span of the current data display. The scroll bar allows one to scroll backward and forward in time between the earliest and latest available data packets. The earliest and latest available data packets are indicated below the scroll bar in HH:MM:SS with respect to midnight today. If the data extends backwards to previous days, a 'J-N' is added to the axis label. The _Live_ checkbox indicates that the displays show the most recently available data. Scrolling backward in time will automatically uncheck the _Live_ selection. Select _Live_ again to automatically move to the latest available data and to continuously update. 

* **Time Series** Displays data as strip charts. The abscissa measures time while the ordinates show various analog values and the visibility of the manipulandum, target frame and wrist box markers. A pull-down menu allows the user to select different collections of strip charts to be displayed. The _Filter_ checkbox controls whether a recursive low-pass filter is applied to the data prior to being display while the _Autoscale_ checkbox controls whether the abscissa is scaled to match the limits of the data within the defined time window.

* **Markers** Displays the current visibility of the CODA markers.
* **Targets** Displays the current state of the visible targets on the vertical target mast (top row) and horizontal workspace tablet (bottom row) targets.
* **Sound** Displays the state of the sound generator. 
* **Cradles** Displays the contents of each of the mass cradles. LMS correspond to the large, medium and small masses.
* **Acquire** Indicates when GRIP is acquiring (storing) data. The letter 'A' is displayed when markers and analog data are being acquired and stored, while the letter 'F' indicates that the webcam is actively storing images.

* **Workspace Tablet Display** Shows what the subject is seeing on the GRIP hardware in terms of text, picture and control buttons. The window will display either the current state, based on the most recently acquired housekeeping packet received from GRIP, or the display corresponding to the step that has been manually selected in the _Script Navigator_.
* **Message Type** Indicates the type of message and picture that is being displayed. Possible values are 'Status' meaning that the script will continue to advance, 'Query' when the display is waiting for an action by the subject and 'Alert' indicating that an anomaly has been detected that requires subject intervention. NB: The status may also indicate that a test defined by the current step is pending, but that the outcome is not yet known and that the corresponding Alert has not been triggered. 
* **Live** Determines whether the current display corresponds to the most recently received packets from GRIP or whether it corresponds to a state that has been manually selected in the  _Script Navigator_.
* **Error** Indicates an error state of the GRIP script engine. Typically, this means that one of the tests of the data applied after a trial has failed and the subject is being queried to continue or not.
* **Script Navigator** Indicates the ID numbers for the **Subject**, **Protocol**, **Task** and **Step** that is being displayed. If in _Live_ mode, will indicate the ID numbers corresponding to the current state of the GRIP machine. If not in _Live_ mode, these fields will indicate the ID numbers for the subject, protocol, task and step selected int he corresponding boxes below the _Script Navigator_ may be used to manually jump to a specified step (Edit the field and press _GoTo_). The _Step_ button can be used to move to the next non-comment line in the current Task.

**Notes** 
* Normal forces must be at least 0.5 N for the CoP to be defined.
* The time window defined by _Data Display_ applies to both the strip charts and the phase plots.
* The Markers, Targets, Sound, Cradles and Acquire fields always show the current (latest available) state of the GRIP hardware, independent of the _Data Display_ settings or the _Live_ status of the strip charts or workspace tablet display.
* The system menu in the upper left corner includes an 'About ...' selection that can be used to show the version and build information for the GripMMI program.