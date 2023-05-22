

# Installation

This page will guide you to run our application starting from downloading the repository. It is intended for users who wish to simply download and run the app.

For information on editing the source code and re-bundling the app, see the "Environment Setup" page in the "Making Changes" section in the sidebar.


---
# ***[IMPORTANT]*** Prerequisites for use

As of v1.0.0, Windows users must have:
* sed for windows must be installed and on PATH
    * Download here: https://gnuwin32.sourceforge.net/packages/sed.htm
* Radiance must be installed and on the PATH
    * Download here: https://floyd.lbl.gov/radiance/framed.html
* HDRgen must be installed and on the PATH
    * Windows release here: http://anyhere.com/#:~:text=Unsupported%20command%2Dline%20HDR%20image%20builder%20for%20Windows
* Git must be installed so you can clone, edit, then push changes to our source code repository
    * This is not a requirement if you only wish to use the current working version of the app, but it is an option.
    * Download here: https://git-scm.com/downloads
    * I like using a git GUI interface like Fork (see: https://git-fork.com/)



---
# 1. Downloading the source code from the repository

You can download the latest release of the project by clicking on the latest release in the "Releases" section on the repository "Code" tab:

![windows_download_1](https://github.com/XiangyuLijoey/HDRICalibrationTool/assets/91287753/f3a0fd67-a180-4c7e-afa4-2352ef47ed5c)


Next, scroll down to the "Assets" section, and click to download the .zip file to the desired location on your computer. You can then unzip this.

![windows_install_2](https://github.com/XiangyuLijoey/HDRICalibrationTool/assets/91287753/145e4579-a823-487d-947d-16ae9e578fd9)


Alternatively, on the "Code" tab of the repository, click the green "Code" dropdown button and choose the "Download Zip" option. Once it downloads, you can unzip it to your desired location.

![image](https://github.com/XiangyuLijoey/HDRICalibrationTool/assets/91287753/f53e9493-05ca-4dd7-8645-84f95e8b07a4)


---
# 2. Launching the application
Once your code is downloaded and unzipped, you should have the directory '~\HDRICalibrationTool', where the '\~' means whatever parent directory you have on your machine. This is the root directory of our app.

Inside the app's root directory, you will find an executable called 'HDRICalibrationTool-windows.exe', which you can double-click to run, and the app will launch!

![image](https://github.com/XiangyuLijoey/HDRICalibrationTool/assets/91287753/aa73e0f2-e789-40e0-a61e-50fc55a2d6db)


***[IMPORTANT]*** Please do not move the 'HDRICalibrationTool-windows.exe' file from the root directory, nor any of the source files in the following directories:
* '~\HDRICalibrationTool\main.py'
* '~\HDRICalibrationTool\src'
* '~\HDRICalibrationTool\submodules'

***If you wish to relocate the .exe file to a more convenient location, you can create a shortcut and move the shortcut.***


---
# Windows-specific troubleshooting

Here are some issues and potential solutions we came up with while developing the application.


## Radiance/HDRGen/Python/sed not found
Ensure these apps are all on your PATH (see: https://learn.microsoft.com/en-us/previous-versions/office/developer/sharepoint-2010/ee537574(v=office.14))

### My apps are on my PATH and still getting an error
Restart your machine after adding to PATH.

## Application and console window closes with no error message
You can check the 'temp' directory located at ~\HDRICalibrationTool\dist\HDRICalibrationTool\temp and look at the file sizes. If any are 0 Bytes, the step that creates that output has an issue.

### output9.hdr and output10.hdr both have a size of 0KB
A common cause for this is that 'sed for windows' is not installed, or it's not on the system PATH. It's worth noting that after adding it to the PATH, restarting the computer may be necessary for it to be found on PATH.

Ensure 'sed for windows' is on the system PATH. The default install location is something like 'C:\Program Files (x86)\GnuWin32', and I added the directory 'C:\Program Files (x86)\GnuWin32\bin' to my PATH so that 'sed.exe' inside of the \bin folder could be found

## After using PyInstaller to rebundle the app after changes, the terminal closes and the app won't open
You can open command prompt or powershell in the directory of the .exe file, and run it from command prompt. The error the app outputs before instantly closing will now print to the terminal window and you can read the error.