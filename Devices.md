
This page provides an overview of the devices supported by homebridge-hue.

Note: needs to be updated with devices supported by deCONZ gateway.

### 1. Introduction
For each device, the overview table lists the corresponding Hue bridge resource and the HomeKit services that homebridge-hue creates for each resource.  Custom services are marked with an asterisk (\*).  Devices and services marked with a plus (+) are not yet implemented.

Some Hue bridge resources do not correspond to a connected device.  These are listed under the _Hue bridge_ device, at the end of the overview.  For some of these, like the built-in `Daylight` sensor, homebridge-hue creates a separate accessory (with a corresponding `AccessoryInformation` service), for others, like schedules, homebridge-hue adds the corresponding services to the Hue bridge accessory.  See notes below for details.

### 2. Overview
Device | Bridge Resource | HomeKit Service
------ | --------------- | ---------------
Hue motion sensor |  <br>`ZLLPresence` sensor<br>`ZLLLightLevel` sensor<br>`ZLLTemperature` sensor<br><br> | `AccessoryInformation` <br>`MotionSensor` <br>`LightSensor` <br>`TemperatureSensor` <br>`Battery`
Hue tap | `ZGPSwitch` sensor | `AccessoryInformation`<br> `StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`HueResource`*
Hue dimmer switch | `ZLLSwitch` sensor | `AccessoryInformation`<br> `StatelessProgrammableSwitch`<br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`HueResource`* <br>`Battery`
Dimmable light<br>Dimmable plug-in unit<br>Color temperature light<br>Color light<br>Extended color light | light | `AccessoryInformation` <br>`Lightbulb`
On/Off plug-in unit | light | `AccessoryInformation` <br>`Switch`
Multisource luminaire+ | <br>`Luminaire` group<br>`LightSource` group<br>light | `AccessoryInformation`+ <br>`Lightbulb`+ <br>`Lightbulb`+ <br>`Lightbulb`+
Wireless ballast | <br>light<br>light | `AccessoryInformation` <br>`Lightbulb` <br>`Lightbulb`
Hue bridge | config | `AccessoryInformation`<br>`HueBridge`\* <br>`StatelessProgrammableSwitch`
Hue bridge | schedule | `HueResource`\*
Hue bridge | rule | `HueResource`\*
Hue bridge | scene | _(not supported)_
Hue bridge | resourcelink | _(not supported)_
Hue bridge | capabilities | _(not supported)_
Hue bridge | `Daylight` sensor | `AccessoryInformation`<br>`LightSensor`
Hue bridge | `CLIPSwitch` sensor | _(not supported)_
Hue bridge | `CLIPOpenClose` sensor | `AccessoryInformation`<br>`ContactSensor`
Hue bridge | `CLIPPresence` sensor | `AccessoryInformation`<br>`MotionSensor`
Hue bridge | `Geofence` sensor | `AccessoryInformation`<br>`MotionSensor`
Hue bridge | `CLIPTemperature` sensor | `AccessoryInformation`<br>`TemperatureSensor`
Hue bridge | `CLIPHumidity` sensor | `AccessoryInformation`<br>`HumiditySensor`
Hue bridge | `CLIPPressure` sensor | `Accessory Information`<br>`PressureSensor`\*
Hue bridge | `CLIPLightLevel` sensor | `AccessoryInformation`<br>`LightSensor`
Hue bridge | `CLIPGenericFlag` sensor | `AccessoryInformation`<br>`Switch`
Hue bridge | `CLIPGenericStatus`  sensor| `AccessoryInformation`<br>`HueStatus`\*
Hue bridge | `LightGroup` group | `AccessoryInformation` <br>`Lightbulb` (or `Switch`)
Hue bridge | `Room` group | `AccessoryInformation` <br>`Lightbulb` (or `Switch`)

### 3. Notes

#### Hue Motion Sensor
A Hue motion sensor is exposed on the Hue bridge as three different sensor resources.  Each resource is updated independently, and can be configured independently.  The Hue motion sensor battery is exposed under each resource.  
Although not advertised, the Hue motion sensor measures temperature as well.  This shouldn't come as a surprise, as a passive infrared (PIR) sensor is in fact a thermometer that detects motion based on changes in temperature.

#### Hue Tap / Hue Dimmer Switch
A Hue tap, as well as a Hue dimmer switch, is exposed on the Hue bridge as a single sensor resource.  The `state.buttonevent` attribute encodes which of the four buttons is pressed, or, in case of the dimmer, held or released.  
The four `StatelessProgrammableSwitch` services correspond to the four buttons on the tap or dimmer.  As of iOS 10.3, the built-in Home app uses these for a programmable switch.
The custom `HueSwitch` service holds the sensor attributes that are common to all buttons.

#### Light

#### On/Off plug-in unit

#### Multisource Luminaire
A [multisource luminaire](https://developers.meethue.com/documentation/multisource-luminaires) contains multiple light modules in a single device.  Each light module is exposed on the Hue bridge as a separate light resource.  The luminaire itself is exposed as a `Luminaire` group resource.  When the luminaire has multiple sections, like _Up_ or _Down_, these are exposed as `LightSource` groups.  
Currently, homebridge-hue doesn't recognise a multisource luminaire and exposes the corresponding light and group resources as independent devices.

#### Wireless Ballast
A dresden elektronik [FLS-PP lp](https://www.dresden-elektronik.de/funktechnik/solutions/wireless-light-control/wireless-ballasts/?L=1) wireless ballast provides separate control for the colour LEDs vs the white LEDs of the connected lightstrip.  It is exposed on the Hue bridge as two different light resources, an _Extended color light_ and a _Dimmable light_.

#### Hue Bridge
A Hue bridge itself is exposed as an accessory, with the following services:
  - An `AccessoryInformation` service;
  - A custom service to control and monitor the polling of the bridge by homebridge-hue, to link new apps, and to touchlink devices;
  - A `StatelessProgrammableSwitch` service, tied to the physical button on the bridge;
  - A custom service for each schedule, to enable/disable the schedule;
  - A custom service for each rule, to enable/disable and monitoring the triggering of that rule.

Once homebridge-hue will have changed to homebridge's dynamic accessory model (see issue #4), the bridge accessory will hold the bridge username.  This will eliminate the need to edit `config.json`.
