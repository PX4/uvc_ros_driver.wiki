# Calibration
For the calibration of the camera rig [Kalibr](https://github.com/ethz-asl/kalibr) is being used. We recommend to create a separate catkin workspace for kalibr since it contains 38 packages that need to be checked for every build.

## Running the calibration

### Recording a rosbag
First you have to run the uvc ros driver to publish the raw images.

```bash
roslaunch uvc_ros_driver uvc_ros_driver.launch setCalibration:=0 depthMap:=0 numberOfCameras:=2
```

To see the images during calibration you can use rqt and display the image topics.

```bash
rosrun rqt_gui rqt_gui
```

Open a few image views and select the appropriate topics.

Now that you can see all images, record a rosbag with the april tag (we recommend a 6x6 A0 april tag) visible in all images. Make sure the april tag is fully visible in all images at least once.

```bash
rosbag record -a
```

### Running the calibration

<--!Unfortunately, to calibrate the whole rig and use the depth maps multiple calibrations have to be done.
The first calibration is for the "external" parameters between the stereo pairs. For that the omni-radtan model is being used. -->

<--!```bash
kalibr_calibrate_cameras --target april_6x6.yaml --bag <your_bag>.bag --models omni-radtan omni-radtan omni-radtan omni-radtan omni-radtan omni-radtan omni-radtan omni-radtan --topics /cam0_image /cam1_image /cam2_image /cam3_image /cam4_image /cam5_image /cam6_image /cam7_image -->
```

For the stereo calibration the pinhole-radtan model has to be selected. Run the calibration for all stereo pairs (0,1; 2,3; 4,5; 6,7) and replace the output in the final YAML file.

```bash
kalibr_calibrate_cameras --target april_6x6.yaml --bag <your_bag>.bag --models pinhole-radtan pinhole-radtan --topics /uvc_ros_driver_node/cam_0/image_raw /uvc_ros_driver_node/cam_1/image_raw

```
