The full instructions for compiling, configuring and installing the GripMMI programs can be found in the file "GripMMI Generation and Installation Instructions". 

## Compilation

Source code is provided as Microsoft Visual C++ 2010 Express projects. The installer for this free compiler is provided in _**"vc_web (VS2010 Development Environment).exe"**_ in the _GripInstallItems/_ sub-directory. Compiler options are set to the defaults, except as noted in "GripMMI VC++ 2010 Express Configuration Notes.rtf".

## Installation for Execution Only

The GripMMI program requires the .NET and VS2010 runtime environments. Installer files **_"dotNetFx40_Client_x86_x64.exe"_** and **_"vcredist_x86 (VS2010 Redistributable Official English).exe"_** can be found in the _GripInstallItems/_ sub-directory.

## Configuration and Execution

Briefly, the GripMMI executables are launched by the batch file _**RunGripMMI.bat**_ in the **_GripExecutables/_** sub-directory. User configurable options, such as the read-only directory containing the GRIP scripts and the read/write directory where the GRIP data packets are cached, are modified by editing RunGripMMI.bat. Instructions for editing RunGripMMI.bat are included as comments to the batch file itself.