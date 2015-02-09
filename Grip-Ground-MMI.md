# Introduction

This code project creates a graphical interface to display real-time data from the GRIP (DEX) experiment aboard the ISS. It was created by Psy Phy Consulting on contract to CNES/CADMOS in Toulouse, France. Copyright (c) 2014-2015 Psy Phy Consulting. All rights reserved.

# Theory of Operation

The MMI is built on two main modules. _**GripGroundMonitorClient.exe**_ talks to the EPM CLWS server over TCP/IP. It captures packets sent out by GRIP and stores them in cache files on the local file system. _**GripMMI.exe**_ implements the graphical interface. It reads the packets stored by GripGroundMonitorClient.exe and displays the data and status on the screen. Every two seconds or so it checks to see if there are new packets in the cache files and if so it updates the graphical display. One additional module is provided in executable form for testing purposes. _**CLWSemulator.exe**_ simulates the operation of the CLWS server by acting as an EPM CLWS server, outputting pre-recorded GRIP packets via TCP/IP to GripGroundMonitorClient.exe.

## Configuration and Execution

The 

 _**GripMMILite.exe**_ reads the data packets from the cache files (like GripMMI) and outputs a subset of data to a console window. This simple program must be edited and recompiled to change the information that is displayed. The module