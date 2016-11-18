There is a variety of parameters available to control the multi camera system, please see the table below. The [mavlink parameter](http://qgroundcontrol.org/mavlink/parameter_protocol) protocol is used.

To set parameters use in your code:

```bash
setParam("CAMERA_ENABLE", 0.0f);
```

| Parameter Name        | Description| Value Range|
| ------------- |:-------------:| -----:|
| CAMERA_ENABLE      | enables camera pairs and stereo output | 0x01 - 01FF |
