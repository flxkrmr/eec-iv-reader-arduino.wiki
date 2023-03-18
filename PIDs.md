| PID-Code  | Register Name | Decoding | Unit/Mapping | Description |
| ------------- | ------------- |------------- |------------- |------------- |
|0x01|N|(((val[1] & 0xF) << 8)  \| val[0]) * 4|RPM|Engine Revolution|
|0x04|SAFTOT|val[0] / 4|Degrees|Total spark advance|
|0x05|IACT|((val[1] & 0xF) << 8)  \| val[0]|A/D count|ACT Sensor (Air Temperature)|
|0x06|IECT|((val[1] & 0xF) << 8)  \| val[0]|A/D count|ECT Sensor (Cooling Temperature)|
|0x07|IEGR|((val[1] & 0xF) << 8)  \| val[0]|A/D count|EVP or EPT sensor|
|0x08|IEGO1|(((val[1] & 0xF) << 8)  \| val[0]) / 1000|?|Lambda?|
|0x09|ITP|((val[1] & 0xF) << 8)  \| val[0]|A/D count; (*4.875 for mV?)|Throttle Position|
|0x0C|FUELPW1|(((val[1] & 0xF) << 8)  \| val[0]) * 4|clock ticks | Fuel Pulsewidth |
|0x0E|APT|val[0]|0xFF = Closed; 0x00 = Partly open; 0x01 = Open | Throttle Mode Flag|
|0x0F|ACT|val[0] * 2| Degrees Fahrenheit | ACT = Air charge temperature |
|0x10|ECT|val[0] * 2| Degrees Fahrenheit | ECT = Engine Coolant Temperature |
|0x11|VBAT|val[0]/16|V|Supply Voltage|
|0x15|ISCDTY|((val[1] & 0xF) << 8)  \| val[0]|EEC-IV count|Idle speed control duty cycle|
|0x17|VSBAR| ? |MPH|Filtered vehicle speed|
|0x26|?|?|?|Air Flow Meter?|