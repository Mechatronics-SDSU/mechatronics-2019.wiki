# **CAMERA CALIBRATION**

Author: Mohammad Shafi ma.shafi99@gmail.com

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

Setting 3-D points basically amounts to creating a 2-D numpy array, where each sub array is a numpy array of three elements: an object's x-coordinate in 3-D space, y-coordinate in 3-D space, and z-coordinate in 3-D space. Typically for pose estimation problems, the object is treated as a 2-D object by looking at it facing forward, and all z-coordinates are set to zeros. Exceptions may exist, where parts of the object are further pushed back than the rest, but these cases are rare and it is better to avoid them. Usually, the origin point, (0,0) is set either in the top left corner of the object, or the dead center. For the 2019 RoboSub competition, they were typically set in the center. An example of setting 3-D objects for the 4 inch by 4 inch square shown below would be:

![Example Square](https://github.com/Mechatronics-SDSU/mechatronics-2019/blob/master/doc/images/square.jpg)

```python
object_points = np.array([[-2.0, -2.0, 0.0], [-2.0, 2.0, 0.0], [0.0, 0.0, 0.0], [2.0, -2.0, 0.0], [2.0, 2.0, 0.0]])
```

These points correspond to the top left corner, bottom left corner, center, top right corner, and bottom right corner respectively. The x coordinates go from negative to positive left to right, while the y coordinates go from negative to positive top to bottom.

## **Setting Image Points**

Setting 2-D image points also amounts to setting a 2-D numpy array. However, this time, each sub-array only contains two elements: the x coordinate inside the image, and the y coordinate inside the image. These must be pixel coordinates present in the image. Essentially, the corners and the center coordinates that were set in the example above have exact pixel locations inside the image, and in order to calculate the proper pose, those pixel values must be used. The programmer gets to choose their 3 dimensional points. They can choose what values those points come out to, and where they are. However, the 2 dimensional points are not up to the programmer's discretion, and must be the pixel locations of the programmer's chosen points within the image.

## **Interpreting Rotation and Translation Data**

After setting the points, and calling the solvePnP function, the programmer now has rvec and tvec as return values at their disposal. tvec is a 3 element translation vector, where tvec[0] is the object's x direction away from the center of the camera's lens, tvec[1] is the object's y direction away from the center of the camera lens, and tvec[2] is the object's z direction away from the center of the camera lens. The rotation vector rvec is a 3 element vector which represents what to rotate the camera by to get to the object. The Rodrigues() method can be used on this rvec to pull a 3 by 3 element matrix. Unfortunately, not enough time was left to explore further functionality of the rotation vector or matrix. However, it can be confirmed that the individual elements of rvec **DO NOT** represent yaw, pitch, and roll.

# **MAINTAINING THE CODE**

Current obstacles that have been mapped with solvePnP:

1. Dice
1. Buoy
1. Gate

Of these, only dice has been fully tested and confirmed to have worked, in the trailer and in the water. Buoys have not been built yet, nor do we have any trained weights for them, and while coordinates for the gate were set, they were never tested, and as a result, remain a question mark.

3-D coordinates for obstacles are set in the xmlrpc server. There, the distance coordinates in inches for the dice, buoy, and gate are all stored.

A challenging problem Mechatronics faced was with regards to setting 2-D coordinates. As of right now, the only object detection method the club possesses is the ability to use YOLO v3-tiny, and as such, the 2-D coordinates are currently set using the bounding boxes generated by YOLO. The structure of the code allows for pulling out the x-coordinate, y-coordinate, width, and height, all in pixels, of the detected target images, which is how the 2-D coordinates were set, as it would be close to impossible to manually set pixel coordinates for objects inside an image during a video stream; this is because as the sub moves towards the object, these coordinates could constantly be changing. As a result, constants simply cannot be used. Future methods to improve or add to Percy's pose calculation abilities include:

1. More detection methods than just YOLO v3-tiny. In order to accurately judge where coordinates are inside an image, more methods such as contour mapping or hsv filtering must be used along with YOLO to further select coordinates more accurately.

1. Adding more objects for Percy to detect. Currently, only the dice can be judged, while the buoys and gate pose calculations haven't been fully tested and debugged. In addition, other objects at competition include the torpedo board, garlic, etc.

1. Breaking out functionality for the rotation vector. Understanding what it does and how to use that data for missions could be crucial going forward.

For all and any questions regarding pose calculation, feel free to contact Christian Gould or Adam Loeffler. 