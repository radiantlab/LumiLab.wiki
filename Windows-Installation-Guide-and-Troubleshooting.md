


This page will guide you to running our application starting from cloning the repository.

To run the HDRI Calibration Tool, we will guide you through these steps:
1. Clone the repository
2. Setting up the Python Environment (venv setup and installing dependencies)
3. Bundle with PyInstaller

Once the above steps have been completed, you can navigate to the following directory: 

`~\HDRICalibrationTool\dist\HDRICalibrationTool-windows\`

Here, you will find an executable called "HDRICalibrationTool-windows.exe". Double-click this to run, and the app should launch alongside a terminal window where output will be redirected! 



***
# ***[IMPORTANT]*** Prerequisites for use

As of v1.0.0, Windows users must have:
* Git must be installed so you can clone our source code repository
    * Download here: https://git-scm.com/downloads
    * I like using a git GUI interface like Fork (see: https://git-fork.com/)
* sed for windows must be installed and on PATH
    * Download here: https://gnuwin32.sourceforge.net/packages/sed.htm
* Radiance must be installed and on the PATH
    * Download here: https://floyd.lbl.gov/radiance/framed.html
* HDRgen must be installed and on the PATH
    * Windows release here: http://anyhere.com/#:~:text=Unsupported%20command%2Dline%20HDR%20image%20builder%20for%20Windows
* Python 3 installed and on PATH
    * Python 3.11.1 highly recommended (v1.0.0 of our app is tested with this version)-- minimum Python version that is compatible with all modules unknown.
        * Download version 3.11.1 on this page (scroll down a bit): https://www.python.org/downloads/release/python-3111/
* To build an executable to run the application, certain Python modules are required. See the 'requirements.txt' file in the root directory of the repository for a list; see the 'Installing Dependencies' section below for a tutorial in automatically installing those modules to a Python virtual environment.

***Note: Any directory that is a parent to the tool's cloned repository must **not** contain any space characters.***



***
# 1. Cloning the repository

See the official GitHub documentation for cloning a repository here:

https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository#cloning-a-repository

They have nice image examples to show you how to get our code.

After cloining our repository, you should have a directory somewhere on your machine called '\HDRICalibrationTool'. This is the root-level directory of the app repository.

***Note: Any directory that is a parent to the tool's cloned repository must **not** contain any space characters.***

Alternatively, you could download a .zip of our repository, in the same "Code" drop-down menu where you get the URL to clone the repository.


## 1a. Cloning the radiance_pipeline submodule
Our app is separated into a frontend interface (this HDRICalibrationTool repository) and a backend that hooks into Radiance (see: https://github.com/zimmermannliam/radiance_pipeline).

**You will need to also obtain the submodule files to successfully build and run our application.**

If you have already cloned our repository, you can open a terminal and type the following command (assuming Git is installed):

`git submodule init`

Followed by this command:

`git submodule update`

You can check the directory at '~\HDRICalibrationTool\submodules\radiance_pipeline\' to see if is empty (bad) or if there are files in it (good).

Alternatively, if you have yet to clone our repository yet, you can get both in one 'git clone' step using the following command:

`git clone --recursive https://github.com/thisRepo.git FOLDER_NAME`

Using this command, this repository, along with the radiance_pipeline repository will be cloned into FOLDER_NAME destination directory on your machine.



***
# 2. Setting up the environment

This app uses Python 3's built-in virtual environment library 'venv'. It is recommended to build our app in a virtual environment so that you can ensure the app will run as tested.

This is a brief tutorial, and for more information see the official Python docs here for more details and troubleshooting:
https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/


## 2a. Creating your virtual environment

Using Windows the Command Prompt or PowerShell terminal, navigate to the root of the cloned repository **[^1]** (ex: C:\Users\UserName\Desktop\HDRICalibrationTool\) and run the following command:

`py -m venv env`

This will create a virtual environment called 'env' in the current directory the terminal is running.

Next, to enter (or 'activate', as Python calls it) your virtual environment, run the following command:

`.\env\Scripts\activate`

To double-check you are in your virtual environment at this point, you should now see '(env)' in your terminal before your current working directory path.

To leave the virtual environment 'env', run the command `deactivate` in your Windows terminal.

Creating a virtual environment installs the Python package installer 'pip' for you. This will be necessary to install the dependencies as described in the next section.

**[^1]: A nice shortcut I like to do on Windows is type in 'cmd' (or, 'powershell' works too) into the search bar of the Windows File Explorer in the directory I want to open a Command Prompt terminal in.**

## 2b. Installing dependencies

Now, we can install the dependencies that the app needs to run. All of the minimum modules are already listed and stored in a .txt file in the root directory at \HDRICalibrationTool\requirements.txt.

To easily have Python automatically install these specific modules and the specific versions we tested on, run the following command ***while you are inside of your Python 3.11.1 virtual environment you created above*** (so activate your virtual environment if you deactivated it earlier):

`py -m pip install -r requirements.txt`

This should start installing all of the modules we've specified in requirements.txt, and from there you can bundle the app with PyInstaller, which was just installed for you.



***
# 3 Bundling with PyInstaller (Creating an executable to run)

To bundle the project with PyInstaller, navigate to the root directory /HDRICalibrationTool and open your Python 3.11.1 terminal, and reactivate your virtual environment you created earlier (see 'Create Your Virtual Environment' section above). Run the following command:

`PyInstaller ./HDRICalibrationTool-windows.spec`

This should start the bundling process from the pre-built .spec file (PyInstaller bundle config).

If you have previously bundled the app, a prompt to overwrite the directory will be appear in the Python terminal-- type 'y' to do so and re-bundle the app after any changes are made for the changes to be reflected in the executable.

---
***At this point, you can navigate to ~\HDRICalibrationTool\dist\HDRICalibrationTool-windows\ and run the HDRICalibrationTool-windows.exe to start the app!***
---


## 3a. Recreating the .spec file
If you need to make changes to the .spec file, you can do so by deleting the old .spec file to be replaced (or moving to a different directory), and then building from the command line. A new .spec file will be generated in this process, in addition to the app being bundled.

* Use the '--add-data "[source];[destination]' flag for the files/directories to bundle.
* Use the '-n "[Executable Name]"' flag to rename the resulting directory and executable. 
    * ***It's important to not include any space characters in this new name.***
* Warning: using the '--onefile' flag can cause issues regarding source code file path references to resources.

For Version 1.0.0, this was the command run to bundle and generate the current .spec file:
```
pyinstaller main.py --add-data "src/user_interface/image_preview.py;src/user_interface/image_preview.py" --add-data "src/user_interface/image_uploader.py;src/user_interface/image_uploader.py" --add-data "src/user_interface/ui_main.py;src/user_interface/ui_main.py" --add-data "src/user_interface/upload_file_region.py;src/user_interface/upload_file_region.py" --add-data "src/user_interface/upload_image_region.py;src/user_interface/upload_image_region.py" --add-data "src/assets;src/assets" --add-data "src/styles;src/styles" --add-data "src/progress_window.py;src/progress_window.py" --add-data "submodules/radiance_pipeline;submodules/radiance_pipeline" -n "HDRICalibrationTool-windows"
```

You can ignore the 'build' directory generated upon bundling. Use the executable found in the 'dist' directory.



***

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