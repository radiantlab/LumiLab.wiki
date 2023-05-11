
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

First, ensure PyInstaller is installed via 'pip install PyInstaller'. See the 'Making Changes' page in the 'Step by Step Guide' section in the wiki for more info about additional Python modules required for bundling.

To re-bundle the project with PyInstaller, navigate to the root directory /HDRICalibrationTool and open Python 3 terminal. Run the following  command:

`PyInstaller ./HDRICalibrationTool-windows.spec`

This should start the bundling process from the pre-built .spec file (PyInstaller bundle config).


### Making the .spec file
If you need to make changes to the .spec file, you can do so by deleting the old .spec file to be replaced (or moving to a different directory), and then building from the command line. A new .spec file will be generated in this process, in addition to the app being bundled.

* Use the '--add-data "[source];[destination]' flag for the files/directories to bundle.
* Use the '-n "[Executable Name]"' flag to rename the resulting directory and executable. 
    * ***It's important to not include any space characters in this new name.***
* Warning: using the '--onefile' flag can cause issues regarding source code file path references to resources.

For Version 1.0.0, this was the command run to bundle and generate the current .spec file:
```
pyinstaller main.py --add-data "src/user_interface/image_preview.py;src/user_interface/image_preview.py" --add-data "src/user_interface/image_uploader.py;src/user_interface/image_uploader.py" --add-data "src/user_interface/ui_main.py;src/user_interface/ui_main.py" --add-data "src/user_interface/upload_file_region.py;src/user_interface/upload_file_region.py" --add-data "src/user_interface/upload_image_region.py;src/user_interface/upload_image_region.py" --add-data "src/assets;src/assets" --add-data "src/styles;src/styles" --add-data "src/progress_window.py;src/progress_window.py" --add-data "submodules/radiance_pipeline;submodules/radiance_pipeline" --distpath "$(python -c "import os, sys; print(os.path.dirname(os.path.abspath(sys.argv[0])))")/dist-windows/dist" --workpath "$(python -c "import os, sys; print(os.path.dirname(os.path.abspath(sys.argv[0])))")/dist-windows/build" -n "HDRICalibrationTool-windows"
```

You can ignore the 'build' directory generated upon bundling. Use the executable found in the 'dist' directory.

***
## Windows-specific troubleshooting

### Application and console window closes with no error message
You can check the 'temp' directory located at ~\HDRICalibrationTool\dist\HDRICalibrationTool\temp and look at the file sizes. If any are 0 Bytes, the step that creates that output has an issue.

#### output9.hdr and output10.hdr both have a size of 0KB
A common cause for this is that 'sed for windows' is not installed, or it's not on the system PATH. It's worth noting that after adding it to the PATH, restarting the computer may be necessary for it to be found on PATH.

Ensure 'sed for windows' is on the system PATH. The default install location is something like 'C:\Program Files (x86)\GnuWin32', and I added the directory 'C:\Program Files (x86)\GnuWin32\bin' to my PATH so that 'sed.exe' inside of the \bin folder could be found

### After using PyInstaller to rebundle the app after changes, the terminal closes and the app won't open
You can open command prompt or powershell in the directory of the .exe file, and run it from command prompt. The error the app outputs before instantly closing will now print to the terminal window and you can read the error.