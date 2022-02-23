# Cameras
Cameras are used as the primary and currently the only sensor the robot will make decisions through.

# Basic Functionality Explanation
Cameras are the central sensor that this robotics project will be utilizing. The camera images are fed into object detection, visual odometry, and all other submodules within the codebase to finally determine the robots pathfinding goal. 

Images are always represented as np.ndarray type

Sources are Union[int, str]

Optional flags (show & threadedDisplay) are Bool

# All Files
## cameras.py
### fetchCameraImages
This takes two integers which are the sources for the camera images. These sources are sent into the CaptureManager.getFrame method. If the images are different sizes this will shrink them both to the smallest height, width dimensions. Returns the images.

### getGrayScaleImages
This takes two images and converts them to grayscale. Returns the grayscale images

### showCameras
This takes two images and displays them based on the threadedDisplay flag. These images are concatenated to be displayed as a single image.

### fetchAndShowCameras
This combines the functionality of fetchCameraImages, getGrayScaleImages, and showCameras.

### initCameras
This initializes the CaptureManager class with the two camera sources provided. It loads the undistortion files and then forms the data into the correct form. It will wait for the cameras to read and then fetch and ensure the images are of the correct type. 

### closeCameras
Simply calls stopSources on the CaptureManager

### loadUndistortionFiles
Loads the npy files at the given directory in the config file. 





## CaptureManager.py
This file declares a singleton CaptureManager class which uses threads to acquire and queue frames from the given video sources.
### init
Creates ThreadedCapture objects for each source and puts them in a dictionary. 

### haveCamerasRead
Iterates over all ThreadedCapture objects and checks if they have all begun acquiring frames.

### getFrame
Returns the newest (or next if using a video file) frame in the video stream. 

### getFrames
Returns all frames from getFrame in a dictionary for each capture source.

### updateFPS
Updates the delay (polling rate) of a given thread.

### updateAllFPS
Updates all capture sources with the given delay (or polling rate).

### stopSource
Stops the given capture source

### stopSources
Stops all capture sources. 