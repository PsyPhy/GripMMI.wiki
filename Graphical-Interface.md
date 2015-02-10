This page describes the functionality of the GripMMI graphical interface. Each item below describes one of the screen regions labelled in blue on the graphical display window.

* **Frontal (XY)** Movement of the manipulandum viewed from in front of the subject.
* **Sagital (ZY)** Movement of the manipulandum viewed from the right side of the subject.
* **CoP** Plot of center-of-pressure on the manipulandum. Pink and sky-blue squares show history of CoP within the time window defined by the scroll bar and time-span slider. Blue and red circles show the live CoP, if currently available. 

* **Data Display** Controls in this section determine the real-time data that is being displayed at any moment. The slider at the left determines the time span of the current data display. The scroll bar allows one to scroll backward and forward in time between the earliest and latest available data packets. The earliest and latest available data packets are indicated below the scroll bar in HH:MM:SS with respect to midnight today. If the data extends backwards to previous days, a 'J-N' is added to the axis label. The _Live_ checkbox indicates that the displays show the most recently available data. Scrolling backward in time will automatically uncheck the _Live_ selection. Select _Live_ again to automatically move to the latest available data and to continuously update. 

* **Time Series** Displays data as strip charts. The abscissa measures time while the ordinates show various analog values and the visibility of the manipulandum, target frame and wrist box markers. A pull-down menu allows the user to select different collections of strip charts to be displayed. The _Filter_ checkbox controls whether a recursive low-pass filter is applied to the data prior to being display while the _Autoscale_ checkbox controls whether the abscissa is scaled to match the limits of the data within the defined time window.


**Notes** 
* Normal forces must be at least 0.5 N for the CoP to be defined.
* The time window defined by _Data Display_ applies to both the strip charts and the phase plots.