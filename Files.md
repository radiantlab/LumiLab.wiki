# Files
## Notes on some files used to implement the application

### progress_window.py
This is the class object that is created when the pipeline has enough info to send to Radiance. It creates a RadianceData object (see Radiance Pipeline submodule in Wiki sidebar) and fills it with the user input. It opens a window to show the progress of the process, and updates it over time.

### upload_file_region.py
This is a class for a creating region to insert into the application that has the ability to upload a single file to via drag and drop or a click to browse button. 

It contains functions to perform simple validation on the uploaded file, based on the 4 types of calibration files (vignetting, fisheye correction, camera factor, ND filter) and the camera response function. These parse the uploaded file and depending on the type of file it is expecting, will set a flag 'fileIsValid', which can be accessed from the main window object for further validation logic.

The class stores the file path of the uploaded file into the filePathLabel attribute, and sets the object's appropriate file path property in the main window through the validateFile() function.

### upload_image_region.py
This is a class for a creating region to insert into the application that has the ability to upload images to via drag and drop or a click to browse button.

It is similar to the upload_file_region.py class, except that it stores a list of file paths to the various images that are uploaded instead of 1. The control for removing files from the list is handled in image_preview.py. The display of the image previews is handled by image_uploader.py.

### image_uploader.py
This class helps display the images in the list stored in the upload_image_region class object in a QScrollArea widget. It displays objects of image_preview.py class objects, which have the control for removing an image from the list.

### image_preview.py
This class is to create a visual preview of an uploaded image, and give it a remove button to remove itself from the uploaded list.