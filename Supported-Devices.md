The table below provides an overview of the devices supported by homebridge-hue.

See [Supported Devices](https://developers.meethue.com/documentation/supported-devices) on the Hue Developer's portal for an overview of the different types of lights, sensors, and luminaires supported by the Hue bridge.

Device | Resource | Service | Notes
------ | -------- | ------- | -----
Hue bridge | config | `AccessoryInformation`<br>_(custom)_<br>`Switch`\* <br>`Switch`\* | <br>Heartrate<br>Link button\*<br>Touchlink\*
Hue bridge | schedule | _(custom)_ |
Hue bridge | rule | _(custom)_ |
Hue motion sensor <br>_(motion)_+ | `ZLLPresence` sensor | `AccessoryInformation`<br>`MotionSensor`<br>`BatteryService` |
Hue motion sensor <br>_(light level)_+ | `ZLLLightLevel` sensor | `AccessoryInformation`<br>`LightSensor`<br>`BatteryService` |
Hue motion sensor <br>_(temperature)_+ | `ZLLTemperature` sensor | `AccessoryInformation`<br>`TemperatureSensor`<br>`BatteryService` |
Hue motion sensor<br>_(one accessory)_* |  <br>`ZLLPresence` sensor<br>`ZLLLightLevel` sensor<br>`ZLLTemperature` sensor<br><br> | `AccessoryInformation` <br>`MotionSensor` <br>`LightSensor` <br>`TemperatureSensor` <br>`BatteryService` |
Hue tap | `ZGPSwitch` sensor | `AccessoryInformation`<br> `StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StateFulProgrammableSwitch` | <br>Button 1 <br>Button 2 <br>Button 3 <br>Button 4 <br>State
Hue dimmer switch | `ZLLSwitch` sensor | `StatelessProgrammableSwitch`<br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatefulProgrammableSwitch` <br>`BatteryService` | _On_ <br>_Dim Up_ <br>_Dim Down_ <br>_Off_ <br>State <br><br>
Hue bridge | `Daylight` sensor | `AccessoryInformation`<br>`LightSensor` |
Hue bridge | `CLIPSwitch` sensor | -- | Not supported
Hue bridge | `CLIPOpenClose` sensor | `AccessoryInformation`<br>`ContactSensor` |
Hue bridge | `CLIPPresence` sensor | `AccessoryInformation`<br>`OccupancySensor` |
Hue bridge | `Geofence` sensor | `AccessoryInformation`<br>`OccupancySensor` |
Hue bridge | `CLIPTemperature` sensor | `AccessoryInformation`<br>`TemperatureSensor` |
Hue bridge | `CLIPHumidity` sensor | `AccessoryInformation`<br>`HumiditySensor` |
Hue bridge | `CLIPLightLevel` sensor | `AccessoryInformation`<br>`LightSensor` |
Hue bridge | `CLIPGenericFlag` sensor | `AccessoryInformation`<br>`Switch` |
Hue bridge | `CLIPGenericStatus`  sensor| `AccessoryInformation`<br>_(custom)_ |
On/Off plug-in unit | light | `AccessoryInformation` <br>`Switch` |
Dimmable light<br>Dimmable plug-in unit<br>Color temperature light<br>Color light<br>Extended color light | light | `AccessoryInformation` <br>`Lightbulb` |
Luminaire* | `Luminaire` group<br>`LightSource` group<br>light | `AccessoryInformation` <br>`Lightbulb` <br>`Lightbulb` | <br>Section<br>Light module
[FLS-PP lp](https://www.dresden-elektronik.de/funktechnik/solutions/wireless-light-control/wireless-ballasts/?L=1)* | <br>light<br>light | `AccessoryInformation` <br>`Lightbulb` <br>`Lightbulb` | <br>Colour<br>White
Hue bridge | `LightGroup` group | `AccessoryInformation` <br>`Lightbulb` (or `Switch`) |
Hue bridge | `Room` group | `AccessoryInformation` <br>`Lightbulb` (or `Switch`) |

\* Not yet implemented.  
\+ These will be deprecated once a Hue motion sensor is exposed as one accessory.