# Grip Ground MMI

This code project creates a graphical interface to display real-time data from the GRIP (DEX) experiment aboard the ISS. 

# Theory of Operation

The MMI is built on two main modules. _**GripGroundMonitorClient.exe**_ talks to the EPM CLWS server over TCP/IP. It captures packets sent out by GRIP and stores them in cache files on the local file system. _**GripMMI.exe**_ implements the graphical interface. It reads the packets stored by GripGroundMonitorClient.exe and displays the data and status on the screen. Every two seconds or so it checks to see if there are new packets in the cache files and if so it updates the graphical display.


