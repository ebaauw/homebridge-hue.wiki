The table below provides an overview of the Hue bridge (connected) devices supported by homebridge-hue.

<<<<<<< HEAD:Devices.md
The table shows the device, the corresponding resources on the Hue bridge, and the HomeKit services, that homebridge-hue creates for the device.  The items marked with as asterisk (`*`) are not yet implemented.  Once they will be, the corresponding items marked with a plus (`+`) will be deprecated.
=======
See [Supported Devices](https://developers.meethue.com/documentation/supported-devices) on the Hue Developer's portal for an overview of the different types of lights, sensors, and luminaires supported by the Hue bridge.
>>>>>>> origin/master:Supported-Devices.md

The Hue Developer's portal lists the types of [sensors](https://developers.meethue.com/documentation/supported-sensors), [lights](https://developers.meethue.com/documentation/supported-lights), and [luminaires](https://developers.meethue.com/documentation/multisource-luminaires) supported by the Hue bridge.

<<<<<<< HEAD:Devices.md
Device | Resources | Services
------ | --------- | --------
Hue bridge | config | `AccessoryInformation`<br>_(custom)_<br>`StatelessProgrammableSwitch`\* <br>_(custom)_\* <br>_(custom)_\*
Hue bridge | schedule | _(custom)_
Hue bridge | rule | _(custom)_
Hue motion sensor\* |  <br>`ZLLPresence` sensor<br>`ZLLLightLevel` sensor<br>`ZLLTemperature` sensor<br><br> | `AccessoryInformation` <br>`MotionSensor` <br>`LightSensor` <br>`TemperatureSensor` <br>`BatteryService`
Hue motion sensor+ | `ZLLPresence` sensor | `AccessoryInformation`<br>`MotionSensor`<br>`BatteryService`
Hue motion sensor+ | `ZLLLightLevel` sensor |  `AccessoryInformation`<br>`LightSensor`<br>`BatteryService`
Hue motion sensor+ | `ZLLTemperature` sensor | `AccessoryInformation`<br>`TemperatureSensor`<br>`BatteryService`
Hue tap | `ZGPSwitch` sensor | `AccessoryInformation`<br> `StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StateFulProgrammableSwitch`
Hue dimmer switch | `ZLLSwitch` sensor | `StatelessProgrammableSwitch`<br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatefulProgrammableSwitch` <br>`BatteryService`
Hue bridge | `Daylight` sensor | `AccessoryInformation`<br>`LightSensor`
Hue bridge | `CLIPSwitch` sensor | --
Hue bridge | `CLIPOpenClose` sensor | `AccessoryInformation`<br>`ContactSensor`
Hue bridge | `CLIPPresence` sensor | `AccessoryInformation`<br>`OccupancySensor`
Hue bridge | `Geofence` sensor | `AccessoryInformation`<br>`OccupancySensor`
Hue bridge | `CLIPTemperature` sensor | `AccessoryInformation`<br>`TemperatureSensor`
Hue bridge | `CLIPHumidity` sensor | `AccessoryInformation`<br>`HumiditySensor`
Hue bridge | `CLIPLightLevel` sensor | `AccessoryInformation`<br>`LightSensor`
Hue bridge | `CLIPGenericFlag` sensor | `AccessoryInformation`<br>`Switch`
Hue bridge | `CLIPGenericStatus`  sensor| `AccessoryInformation`<br>_(custom)_
On/Off plug-in unit | light | `AccessoryInformation` <br>`Switch`
Dimmable light<br>Dimmable plug-in unit<br>Color temperature light<br>Color light<br>Extended color light | light | `AccessoryInformation` <br>`Lightbulb`
Luminaire* | <br>`Luminaire` group<br>`LightSource` group<br>light | `AccessoryInformation` <br>`Lightbulb` <br>`Lightbulb` <br>`Lightbulb`
Luminaire+ | `Luminaire` group | `AccessoryInformation` <br>`Lightbulb`
Luminaire+ | `LightSource` group | `AccessoryInformation` <br>`Lightbulb`
Luminaire+ | light | `AccessoryInformation` <br>`Lightbulb`
FLS-PP lp<br>\* | <br>light<br>light | `AccessoryInformation` <br>`Lightbulb` <br>`Lightbulb`
FLS-PP lp<br>+ | light | `AccessoryInformation` <br>`Lightbulb`
FLS-PP lp<br>+ | light | `AccessoryInformation` <br>`Lightbulb`
Hue bridge | `LightGroup` group | `AccessoryInformation` <br>`Lightbulb` (or `Switch`)
Hue bridge | `Room` group | `AccessoryInformation` <br>`Lightbulb` (or `Switch`)

#### Notes
-
- A Hue bridge is exposed a a single accessory, with the following services:
  - An `AccessoryInformation` service;
  - A custom service, _Heartbeat_, to control and monitor the polling of the bridge by homebridge-hue;
  - A `StatelessProgrammableSwitch` service, _Link Button_, tied to the physical link button on the bridge (not yet implemented);
  - A custom service, _Touch Link_, to enable touchlink (not yet implemented);
  - A custom service, _Search_, to control and monitor searching for new ZigBee devices (not yet implemented);
  - A custom service for each schedule, to enable/disable the schedule;
  - A custom service for each rule, to enable/disable and monitoring the triggering of that rule.
- A Hue motion sensor is exposed on the Hue bridge a three different sensors.  For now, homebridge-hue creates a  separate accessory for sensor.  Eventually homebridge-hue will create a single accessory combining the services of the three sensors.
- As of iOS 10.3, Apple's Home app supports a programmable switch as an accessory with a `StatelessProgrammableSwitch` service per button.  Prior to iOS 10.3, homebridge-hue would expose
- A Philips luminaire is exposed on the Hue bridge as multiple lights, one for each module, and groups, a `Luminaire` group for the luminaire itself and a `LightSource` group for each section.
- A dresden elektronik [FLS-PP lp](https://www.dresden-elektronik.de/funktechnik/solutions/wireless-light-control/wireless-ballasts/?L=1) wireless ballast is exposed on the Hue bridge as two different lights, a color light and a color temperature light.
=======
\* Not yet implemented.  
\+ These will be deprecated once a Hue motion sensor is exposed as one accessory.
>>>>>>> origin/master:Supported-Devices.md
