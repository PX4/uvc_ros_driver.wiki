There is a variety of parameters available to control the multi camera system, please see the table below. The [mavlink parameter](http://qgroundcontrol.org/mavlink/parameter_protocol) protocol is used.

To set parameter CAMERA_ENABLE to 00 you can use:

```bash
setParam("CAMERA_ENABLE", 0.0f);
```

| Parameter Name        | Description| Value Range|
| ------------- |:-------------:| -----:|
| CAMERA_ENABLE      | enables camera pairs and stereo output | 0x01 - 01FF |

| PARAM_CCX_CAMx| principal point x direction | |
| PARAM_CCY_CAMx| principal point y direction | |
| PARAM_FCX_CAMx| focal length x direction |  |
| PARAM_FCY_CAMx| focal length y direction |  |
| PARAM_KC1_CAMx| radial distortion param 1 |  |
| PARAM_KC2_CAMx| radial distortion param 2 |  |
| PARAM_P1_CAMx| tangential distortion param 1 |  |
| PARAM_P2_CAMx| tangential distortion param 2 |  |
| PARAM_H11_CAMx| homography matrix|  |
| PARAM_H12_CAMx| homography matrix|  |
| PARAM_H13_CAMx| homography matrix|  |
| PARAM_H21_CAMx| homography matrix|  |
| PARAM_H22_CAMx| homography matrix|  |
| PARAM_H23_CAMx| homography matrix|  |
| PARAM_H31_CAMx| homography matrix|  |
| PARAM_H32_CAMx| homography matrix|  |
| PARAM_H33_CAMx| homography matrix|  |

| STEREO_P1_CAMx| SGM penalty | 0-255 |
| STEREO_P2_CAMx| SGM penalty | 0-255 |
| STEREO_TH_CAMx| Stereo threshold | 0-255 |
| STEREO_LR_CAMx| Stereo LR-check | 0-31|
| STEREO_FP_CAMx| Stereo flip enable L-R | 0 / 1|
| STEREO_OF_CAMx| Stereo disparity offset | 0-127|
| STEREO_CE_CAMx| Stereo cost table output enable| 0 / 1|
| STEREO_MP_01| Stereo multi pass enable| 0 / 1|

| CAMERA_H_FLIP,
| CAMERA_H_EQUAL,
| CAMERA_AUTOEXP,
| CAMERA_EXP,
| CAMERA_MIN_E,
| CAMERA_MAX_E,
| CAMERA_DES_EG,
| CAMERA_LP_E,
| CAMERA_SKP_E,
| CAMERA_AUTOG,
| CAMERA_GAIN,
| CAMERA_MAX_G,
| CAMERA_LP_G,
| CAMERA_SKP_G,
| CAMERA_ENABLE,
| CALIB_GAIN,

| SETCALIB,
| RESETMT9V034,
| RESETICM20608,
| IMU_ENABLE,
| GYRO_RANGE,
| GYRO_LP,
| ACCEL_RANGE,
| ACCEL_LP,
