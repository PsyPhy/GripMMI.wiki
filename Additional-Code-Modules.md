* _**GripMMIlite**_ creates an executable that reads the data packets from the cache files (like GripMMI) and outputs a subset of data to a console window. This simple program must be edited and recompiled to change the information that is displayed. 

* _**Grip**_ provides functions for constructing and interpreting the GRIP (DEX) data packets and provides routines for handling vectors and matrices and for processing force transducer information from the GRIP hardware.

* **_PsyPhy2dGraphicsLib_** provides routines for drawing simple graphs on the screen. It is used to display strip charts of various data values and to display XY plots of the manipulandum trajectory and center-of-pressure.

* **_PsyPhyGraphicsTest_** provides a simple program to test the functionality of the PsyPhy2dGraphicsLib module.

* **_GripMMIVersionControl_** provides a mechanism to share build and release information between the different code modules.

* **_GripMMIShowVersionInfo_** implements a console program that simply outputs the current release and build information in text format. It is used during the build process to timestamp the released executables.

* **_CreateStandaloneGripMMI_** is a Makefile project that exports the most recent executables in an orderly fashion. Performing a 'rebuild' of this project will recompile all of the code and transfer the executables to the _GripExecutables_ directory. It will also clean the _GripCache_ directory in preparation for a new build.