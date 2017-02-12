The table below provides an overview of the devices supported by homebridge-hue.


Device | Resource | Type | Service | Notes
------ | -------- | ---- | ------- | -----
Hue bridge | bridge | -- | `AccessoryInformation`<br>_(custom)_ | <br>_Heartrate_ service
Hue bridge | schedule | -- | _(custom)_ | Schedule service
Hue bridge | rule | -- | _(custom)_ | Rule service
Hue motion sensor <br>_(motion)_ | sensor | `ZLLPresence` | `AccessoryInformation`<br>`MotionSensor`<br>`BatteryService` |<br><br>Battery
Hue motion sensor <br>_(light level)_ | sensor | `ZLLLightLevel` | `AccessoryInformation`<br>`LightSensor`<br>`BatteryService` |<br><br>Battery
Hue motion sensor <br>_(temperature)_ | sensor | `ZLLTemperature` | `AccessoryInformation`<br>`TemperatureSensor`<br>`BatteryService` |<br><br>Battery
Hue motion sensor<br>_(future)_ | sensor<br>sensor<br>sensor<br>sensor<br>sensor | `ZLLPresence`<br>`ZLLPresence`<br>`ZLLLightLevel`<br>`ZLLTemperature`<br>`ZLLPresence`<br> | `AccessoryInformation` <br>`MotionSensor` <br>`LightSensor` <br>`LightSensor` <br>`BatteryService` | <br><br><br><br>Battery
Hue tap | sensor | `ZGPSwitch` | `AccessoryInformation`<br> `StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StateFullProgrammableSwitch` | <br>Button 1 <br>Button 2 <br>Button 3 <br>Button 4 <br>Sensor state and config
Hue dimmer switch | sensor | `ZLLSwitch` | `StatelessProgrammableSwitch`<br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatefullProgrammableSwitch` <br>`BatteryService` | _On_ button <br>_Dim Up_ button <br>_Dim Down_ button <br>_Off_ button <br>Sensor state and config <br>Battery
Daylight sensor | sensor | `Daylight` | `LightSensor` |
CLIP sensor | sensor | `CLIPSwitch` | -- | Not supported
CLIP sensor | sensor | `CLIPOpenClose` | `ContactSensor` |
CLIP sensor | sensor | `CLIPPresence`<br>`Geofence` | `OccupancySensor` |
CLIP sensor | sensor | `CLIPTemperature` | `TemperatureSensor` |
CLIP sensor | sensor | `CLIPHumidity` | `HumiditySensor` |
CLIP sensor | sensor | `CLIPLightLevel` | `LightSensor` |
CLIP sensor | sensor | `CLIPGenericFlag` | `Switch` |
CLIP sensor | sensor | `CLIPGenericStatus` | _(custom)_ |
Light | light | `On/Off plug-in unit` | `Switch` |
Light | light | `Dimmable light`<br>`Color temperature light`<br>`Color light`<br>`Extended color light` | `Lightbulb` |
