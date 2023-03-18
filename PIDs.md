| PID-Code  | Register Name | Decoding |Factor| Unit | Description |
| ------------- | ------------- |---|------------- |------------- |------------- |
|0x01|N|((val[1] & 0xF) << 8)  \| val[0]|4|RPM|Engine Revolution|
|0x08|IEGO1|((val[1] & 0xF) << 8)  \| val[0]|1/1000|?|Lambda?|
|0x0D|LAMBSE1|((val[1] & 0xF) << 8)  \| val[0]|(4.875 for mV?)|count|Throttle Position|