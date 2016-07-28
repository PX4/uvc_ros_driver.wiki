<img src="https://raw.github.com/wiki/PX4/uvc_ros_driver/images/omni_rig.jpeg" width="300" height="250" />

## Introduction
uvc ros driver is a ROS package that publishes video streams from USB video devices. It is made for devices that send multiple grayscale images as well as IMU data encoded in a color image stream. The current hardware is a composite usb device with three interfaces:

1. [USB Video Device](https://en.wikipedia.org/wiki/USB_video_device_class)
2. [Communication Device](https://en.wikipedia.org/wiki/USB_communications_device_class)
3. [Mass Storage Device](https://en.wikipedia.org/wiki/USB_mass_storage_device_class)

All the interfaces use standard built in drivers. The video interface is used to stream out video data, the communication interface to set and get parameters of the cameras and the mass storage device holds the calibration data of the cameras.

To **install** the ros node, please see the [installation instructions](https://github.com/PX4/uvc_ros_driver/wiki/installation)

To **run** the ros node, run this command:
```sh
roslaunch uvc_ros_driver uvc_ros_driver.launch
```
## Parameters

There are a few parameters available:

* numberOfCameras: set the number of connected cameras [2,4,6,8]
* setCalibration: enable lens distortion/rectification output [0,1]
* depthMap: enable depthMap output in odd camera streams [0,1]
* calibrationMode: throttles the framerate for calibration rosbag record [0,1]

To run the node with 4 cameras attached, calibration loaded and depthmap output enabled run this command:
```sh
roslaunch uvc_ros_driver uvc_ros_driver.launch setCalibration:=1 depthMap:=1 numberOfCameras:=4
```

## Authors
* Dominik Honegger ([email](dominik.honegger@inf.ethz.ch))
* Lorenz Meier ([email](lorenz.meier@inf.ethz.ch))
* Nicolas de Palézieux ([email](depnicol@ethz.ch))
* Christoph Tobler ([email](toblech@ethz.ch))
* Simone Guscetti ([email](simonegu@ethz.ch))

