Once you have uploaded all of your images to merge, the camera settings, and any necessary calibration and response function files, you can click the green "Go" button on the left sidebar in the app.

## Missing files and empty fields
If there is an issue with your input, the pipeline will not start and you will be told what needs to change.

![image](https://github.com/XiangyuLijoey/HDRICalibrationTool/assets/91287753/e489f8e7-c923-44ac-b601-4c9fc6112a9b)

---
## Invalid files
If you have uploaded a calibration or response function file and it is telling you that it it invalid, it may be formatted incorrectly or missing a variable definition-- see the '~\HDRICalibrationTool\examples\inputs\parameters' directory for examples of each file. For specific formatting, see Clotilde Pierson's research paper linked in the "Home" page of this GitHub Wiki.

![image](https://github.com/XiangyuLijoey/HDRICalibrationTool/assets/91287753/d1c7301b-2e52-4270-8cd6-8346e6599a49)


---
## Successful pipeline start
Once all your input is valid, upon clicking the "Go" button, a progress bar window will appear showing you the progress of the pipeline.

Note:
* On some machines, merging exposures may take a few minutes.
* On Windows, you may see multiple terminal windows open and close rapidly-- that is caused by the Radiance software.

![image](https://github.com/XiangyuLijoey/HDRICalibrationTool/assets/91287753/4baa3804-3e6b-4fdc-bd17-12c259c88c48)

---
## Cancelling an active pipeline process

If you would like to cancel the current pipeline, click the red "Cancel" button in the progress bar window. 

***The cancellation of the pipeline may not be instantaneous. The cancel will be queued, and once the currently-running step in the pipeline completes, the pipeline will cancel.***

![image](https://github.com/XiangyuLijoey/HDRICalibrationTool/assets/91287753/a4333089-e11c-4e27-b6e7-ad0647327773)

![image](https://github.com/XiangyuLijoey/HDRICalibrationTool/assets/91287753/93acdcea-b609-46f0-9def-4a5c5467379c)

![image](https://github.com/XiangyuLijoey/HDRICalibrationTool/assets/91287753/9014e525-0a51-4b25-b46f-36b87bfdecdf)
