![rig](https://raw.github.com/wiki/PX4/uvc_ros_driver/images/omni_rig.jpeg)

## Introduction
uvc ros driver is a ROS package that publishes video streams from USB video devices. It is made for devices that send multiple grayscale images as well as IMU data encoded in a color image stream.

To run the software, run this command:
```sh
roslaunch uvc_ros_driver uvc_ros_driver.launch
```

Parameter list:

* numberOfCameras: set the number of connected cameras [2,4,6,8]
* setCalibration: enable lens distortion/rectification output [0,1]
* depthMap: enable depthMap output in odd camera streams [0,1]

## Authors
* Dominik Honegger ([email](dominik.honegger@inf.ethz.ch))
* Lorenz Meier ([email](lorenz.meier@inf.ethz.ch))
* Nicolas de Palézieux ([email](depnicol@ethz.ch))
* Christoph Tobler ([email](toblech@ethz.ch))
