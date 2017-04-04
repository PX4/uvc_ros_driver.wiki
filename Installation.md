# Prerequisites
Install these four software modules beforehand: ROS indigo, ait_ros_messages ROS package, libusb and libuvc.

* [ROS indigo](http://wiki.ros.org/indigo/Installation/Ubuntu)
* [ait_ros_messages](https://github.com/ethz-ait/ait_ros_messages)
```bash
cd ~/catkin_ws/src
git clone https://github.com/ethz-ait/ait_ros_messages
```

* [libusb](http://libusb.info/)
```bash
sudo apt-get install libusb-1.0-0-dev
```

* [libuvc](https://int80k.com/libuvc/doc/)
```bash
git clone https://github.com/ktossell/libuvc
cd libuvc
mkdir build
cd build
cmake ..
make && sudo make install
```

# Installation
Clone this repository in your catkin workspace.
```bash
cd ~/catkin_ws/src
git clone https://github.com/PX4/uvc_ros_driver
```
## MAVLink Submodule

This package depends on MAVLink. To initialize and check out the submodule, run this:

```bash
cd ~/catkin_ws/src/uvc_ros_driver
git submodule init
git submodule update --recursive
```

## Building

Build using `catkin_make` according to the ROS [instructions ](http://wiki.ros.org/catkin/Tutorials).

```bash
cd ~/catkin_ws/
catkin_make
```

## Set up Permissions

To get proper permissions for the USB device, run the following script with the device attached:
```bash
cd ~/catkin_ws/src/uvc_ros_driver
sudo ./install.sh
```
Log out of Ubuntu and Log back in. Unplug the device and plug it back in to load it with the new permissions.


# Running the driver
```bash
roslaunch uvc_ros_driver uvc_ros_driver.launch
```

The camera images and IMU messages will be published on the topic `/uvc_camera/cam_x/image_raw` and `/uvc_camera/cam_x/imu`
