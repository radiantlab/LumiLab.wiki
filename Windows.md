
For Windows users, the app was bundled using PyInstaller.

To use the HDRI Calibration Tool, clone the repository, and navigate to the following directory:
~\HDRICalibrationTool\dist\HDRICalibrationTool-windows\

Here, you will find an executable called "HDRICalibrationTool-windows.exe". Double-click this to run, and the app should launch alongside a terminal window where output will be redirected. 


***
## ***IMPORTANT*** Prerequisites for use

As of v0.9, Windows users must:
- sed for windows must be installed and on PATH (see: https://gnuwin32.sourceforge.net/packages/sed.htm)
- Radiance must be installed and on the PATH
- HDRgen must be installed and on the PATH (see: http://anyhere.com/)
- Any directory that is a parent to the tool's cloned repository must **not** contain any space characters


***
## Bundling with PyInstaller

First, ensure PyInstaller is installed via 'pip install PyInstaller'.

To re-bundle the project with PyInstaller, use the '--add-data "[source];[destination]' flag for the files/directories to bundle.
Use the '-n "[Executable Name]"' flag to rename the resulting directory and executable. 
***It's important to not include any space characters in this new name.***

For Version 0.9, this was the command run:
```
pyinstaller main.py --add-data "image_preview.py;." --add-data "image_uploader.py;." --add-data "progress_window.py;." --add-data "ui_main.py;." --add-data "upload_file_region.py;." --add-data "upload_image_region.py;." --add-data "assets;assets" --add-data "radiance_pipeline;radiance_pipeline" --add-data "styles;styles" --hidden-import shiboken2.shiboken2 -n "HDRICalibrationTool"
```


***
## Windows-specific troubleshooting

### Application and console window closes with no error message
You can check the 'temp' directory located at ~\HDRICalibrationTool\dist\HDRICalibrationTool\temp and look at the file sizes. If any are 0 Bytes, the step that creates that output has an issue.

#### output9.hdr and output10.hdr both have a size of 0KB
A common cause for this is that 'sed for windows' is not installed, or it's not on the system PATH. It's worth noting that after adding it to the PATH, restarting the computer may be necessary for it to be found on PATH.

Ensure 'sed for windows' is on the system PATH. The default install location is something like 'C:\Program Files (x86)\GnuWin32', and I added the directory 'C:\Program Files (x86)\GnuWin32\bin' to my PATH so that 'sed.exe' inside of the \bin folder could be found

### After using PyInstaller to rebundle the app after changes, the terminal closes and the app won't open
You can open command prompt or powershell in the directory of the .exe file, and run it from command prompt. The error the app outputs before instantly closing will now print to the terminal window and you can read the error.