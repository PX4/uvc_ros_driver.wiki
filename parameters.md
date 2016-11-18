There is a variety of parameters available to control the multi camera system, please see the table below. The [mavlink parameter](http://qgroundcontrol.org/mavlink/parameter_protocol) protocol is used.

To set parameter CAMERA_ENABLE to 0.0 you can use:

```bash
setParam("CAMERA_ENABLE", 0.0f);
```

| Parameter Name        | Description| Value Range|
| ------------- |:-------------:| -----:|
| CAMERA_ENABLE      | enables camera pairs and stereo output | 0x01 - 01FF |

	PARAM_CCX_CAM0,
	PARAM_CCY_CAM0,
	PARAM_FCX_CAM0,
	PARAM_FCY_CAM0,
	PARAM_KC1_CAM0,
	PARAM_KC2_CAM0,
	PARAM_P1_CAM0,
	PARAM_P2_CAM0,
	PARAM_H11_CAM0,
	PARAM_H12_CAM0,
	PARAM_H13_CAM0,
	PARAM_H21_CAM0,
	PARAM_H22_CAM0,
	PARAM_H23_CAM0,
	PARAM_H31_CAM0,
	PARAM_H32_CAM0,
	PARAM_H33_CAM0,

	
	STEREO_P1_CAM1,
	STEREO_P2_CAM1,
	STEREO_TH_CAM1,
	STEREO_LR_CAM1,
	STEREO_FP_CAM1,
	STEREO_OF_CAM1,
	STEREO_CE_CAM1,

	STEREO_MP_01,

	CAMERA_H_FLIP,
	CAMERA_H_EQUAL,
	CAMERA_AUTOEXP,
	CAMERA_EXP,
	CAMERA_MIN_E,
	CAMERA_MAX_E,
	CAMERA_DES_EG,
	CAMERA_LP_E,
	CAMERA_SKP_E,
	CAMERA_AUTOG,
	CAMERA_GAIN,
	CAMERA_MAX_G,
	CAMERA_LP_G,
	CAMERA_SKP_G,
	CAMERA_ENABLE,
	CALIB_GAIN,

	SETCALIB,
	RESETCALIB,
	RESETMT9V034,
	RESETICM20608,
	IMU_ENABLE,
	GYRO_RANGE,
	GYRO_LP,
	ACCEL_RANGE,
	ACCEL_LP,
