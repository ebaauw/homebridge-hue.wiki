This page provides an overview of the HomeKit service types used by homebridge-hue.

### 1. Introduction

### 2. Overview
HomeKit Service | Bridge Resource | Device
--------------- | --------------- | ------
`AccessoryInformation` | _(any)_ | _(any)_
`Battery` | `ZLLPresence` sensor <br>`ZLLLightLevel` sensor <br>`ZLLTemperature` sensor <br>`ZLLSwitch` sensor | Hue motion sensor <br>Hue motion sensor <br>Hue motion sensor <br>Hue dimmer switch
`ContactSensor` | `CLIPOpenCLose` sensor | Hue bridge
`Heartbeat`* | config | Hue bridge
`HueResource`* | schedule <br>rule | Hue bridge
`HueStatus`* | `CLIPGenericStatus` sensor | Hue bridge
`HueSwitch`* | `ZLLSwitch` sensor <br>`ZGPSwitch` sensor | Hue dimmer switch<br>Hue tap
`HumiditySensor` | `CLIPHumidity` sensor | Hue bridge
`Lightbulb` | light<br>group | Light<br>Hue bridge
`LightSensor` | `ZLLLightLevel` sensor <br>`Daylight` sensor <br>`CLIPLightLevel` sensor | Hue motion sensor <br>Hue bridge <br>Hue bridge
`MotionSensor` | `ZLLPresence` sensor | Hue motion sensor
`Occupancy Sensor` | `CLIPPresence` sensor <br>`Geofence` sensor | Hue bridge
`Pressure Sensor` | `CLIPPressure` sensor <br>`Geofence` sensor | Hue bridge
`StatelessProgrammableSwitch` | `ZLLSwitch` sensor <br>`ZGPSwitch` sensor <br>config | Hue dimmer switch button <br>Hue tap button <br>Hue bridge button
`Switch` | `CLIPGenericFlag` sensor<br>light<br>group | Hue bridge <br>On/Off plug-in unit<br>Hue bridge
`TemperatureSensor` | `ZLLTemperature` sensor <br>`CLIPTemperature` sensor | Hue motion sensor <br>Hue bridge


### 3. Notes
