# **CAMERA CALIBRATION**

OpenCV provides an opensource script for calibrating the cameras in Python which can be found here: https://docs.opencv.org/master/dc/dbb/tutorial_py_calibration.html. 

This page details how to properly find the camera matrix, distortion matrix, and how to optimize those matrices for further operations regarding the pose. The camera matrix and distortion matrix values stored in the xmlrpc server on the GitHub are for the PointGrey camera installed in Percy for the 2019 Robosub Competition. Key items to note for calibration:

1. The more images used for calibrating, the more accurate the calibration becomes. Around 35-50 images were taken and used everytime Mechatronics team members ran a calibration for the 2019 Competition, as opposed to the 10 images OpenCV recommends.

1. A new calibration should be run for every new camera. For example, the calibration script needs to be run again for the Logitech C920s, with a separate set of images taken with the C920s. If a different PointGrey is being used, it is not necessary to retake all the images and rerun the calibration, but it is recommended. Basically, if a different camera type is being used, definitely take images and run the calibration script. If a new camera of the same type is being used, this process is just a recommendation and not a necessity.

1. Hold the chessboard in as many different orientations and poses as possible for better data. Closer to the camera, further away from the camera, vertical, horizontal, diagonal, tilted forward/backwards, sideways, etc. Take pictures with it to the left of the camera's center, right of the camera's center, top left, top right, etc. The more varied poses the camera is given, the more accurate the results will be.

1. Make sure distance units are tracked properly. The chessboard squares used to calibrate Percy's cameras were in inches, so the pose values returned were in inches. In the code, these values were then converted to feet. Other teams at competition had larger chessboards, with each square measuring to about a foot on both sides. Make sure units are consistent.

# **POSE ESTIMATION**

In order to correctly calculate the object's pose with respect to the camera, simply call the solvePnP function like this:

```python
ret, rvec, tvec = cv2.solvePnP(object_points, image_points, cam_matrix, dist_matrix)
```

ret is a boolean variable which specifies whether or not you have a value. rvec and tvec are your rotation and translation vectors; essentially, the pose of your object. object_points refers to the numpy array of 3-D coordinates specified by the programmer. It gives us the location of the objects in the real world. image_points refers to their corresponding location inside the image. This is usually specified in pixels. cam_matrix and dist_matrix are the matrices returned from the calibration step specified above. They must be plugged in to this function. As shown above, calculating object pose isn't terribly difficult, but setting up coordinates properly to accurately gauge distance away from the camera can be quite challenging.

## **Setting Object Points**

## **Setting Image Points**

## **Interpreting Rotation and Translation Data**

# **MAINTAINING THE CODE**