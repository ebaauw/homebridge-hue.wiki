
This page provides an overview of the devices supported by homebridge-hue.

### Introduction
For each device, the overview table lists the corresponding Hue bridge resource and the HomeKit services homebridge-hue creates for each resource.  Services marked with an asterisk (\*) are not yet implemented.

Some devices, like the Hue motion sensor, use multiple Hue bridge resources.  For these devices, homebridge-hue currently creates an accessory per resource, containing the services for that resource.  These accessories are marked with a plus (+).  
Once homebridge-hue will have changed to homebridge's dynamic accessory model (see issue #4) these accessories will be deprecated.  Instead, homebridge-hue will create a single accessory for the device, containing the services of the resources used by the accessory.  These future accessories are marked an asterisk (\*).  See notes below for details.

Some Hue bridge resources do not correspond to a connected device.  These are listed under the _Hue bridge_ device, at the end of the overview.  For some of these, like the built-in `Daylight` sensor, homebridge-hue creates a separate accessory (with a corresponding `AccessoryInformation` service), for others, like schedules, homebridge-hue adds the corresponding services to the Hue bridge accessory.  See notes below for details.

### Overview
Device | Bridge Resource(s) | HomeKit Service(s)
------ | --------------- | ---------------
Hue motion sensor+ | `ZLLPresence` sensor | `AccessoryInformation`<br>`MotionSensor`<br>`Battery`
Hue motion sensor+ | `ZLLLightLevel` sensor |  `AccessoryInformation`<br>`LightSensor`<br>`Battery`
Hue motion sensor+ | `ZLLTemperature` sensor | `AccessoryInformation`<br>`TemperatureSensor`<br>`Battery`
Hue motion sensor\* |  <br>`ZLLPresence` sensor<br>`ZLLLightLevel` sensor<br>`ZLLTemperature` sensor<br><br> | `AccessoryInformation` <br>`MotionSensor` <br>`LightSensor` <br>`TemperatureSensor` <br>`Battery`
Hue tap | `ZGPSwitch` sensor | `AccessoryInformation`<br> `StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>_(custom)_
Hue dimmer switch | `ZLLSwitch` sensor | `StatelessProgrammableSwitch`<br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>_(custom)_ <br>`Battery`
Dimmable light<br>Dimmable plug-in unit<br>Color temperature light<br>Color light<br>Extended color light | light | `AccessoryInformation` <br>`Lightbulb`
On/Off plug-in unit | light | `AccessoryInformation` <br>`Switch`
Luminaire+ | `Luminaire` group | `AccessoryInformation` <br>`Lightbulb`
Luminaire+ | `LightSource` group | `AccessoryInformation` <br>`Lightbulb`
Luminaire+ | light | `AccessoryInformation` <br>`Lightbulb`
Luminaire* | <br>`Luminaire` group<br>`LightSource` group<br>light | `AccessoryInformation` <br>`Lightbulb` <br>`Lightbulb` <br>`Lightbulb`
FLS-PP lp+ | light | `AccessoryInformation` <br>`Lightbulb`
FLS-PP lp+ | light | `AccessoryInformation` <br>`Lightbulb`
FLS-PP lp\* | <br>light<br>light | `AccessoryInformation` <br>`Lightbulb` <br>`Lightbulb`
Hue bridge | config | `AccessoryInformation`<br>_(custom)_<br>`StatelessProgrammableSwitch`\* <br>_(custom)_\* <br>_(custom)_\* <br>_(custom)_\*
Hue bridge | schedule | _(custom)_
Hue bridge | rule | _(custom)_
Hue bridge | scene | _(not supported)_
Hue bridge | resourcelink | _(not supported)_
Hue bridge | capabilities | _(not supported)_
Hue bridge | `Daylight` sensor | `AccessoryInformation`<br>`LightSensor`
Hue bridge | `CLIPSwitch` sensor | _(not supported)_
Hue bridge | `CLIPOpenClose` sensor | `AccessoryInformation`<br>`ContactSensor`
Hue bridge | `CLIPPresence` sensor | `AccessoryInformation`<br>`OccupancySensor`
Hue bridge | `Geofence` sensor | `AccessoryInformation`<br>`OccupancySensor`
Hue bridge | `CLIPTemperature` sensor | `AccessoryInformation`<br>`TemperatureSensor`
Hue bridge | `CLIPHumidity` sensor | `AccessoryInformation`<br>`HumiditySensor`
Hue bridge | `CLIPLightLevel` sensor | `AccessoryInformation`<br>`LightSensor`
Hue bridge | `CLIPGenericFlag` sensor | `AccessoryInformation`<br>`Switch`
Hue bridge | `CLIPGenericStatus`  sensor| `AccessoryInformation`<br>_(custom)_
Hue bridge | `LightGroup` group | `AccessoryInformation` <br>`Lightbulb` (or `Switch`)
Hue bridge | `Room` group | `AccessoryInformation` <br>`Lightbulb` (or `Switch`)

### Notes

- Not all HomeKit apps support custom services.
- Not all HomeKit apps support the `StatelessProgrammableSwitch` service.
- Unsupported services might be might be marked _Not Supported_.  Alternatively, they might simply be missing from the app's _Rooms_ view, appearing only in the app's _Accessories_ view, like the `AccessoryInformation` and `Battery` services.

#### 1. Hue Bridge

A Hue bridge itself is exposed as an accessory, with the following services:
  - An `AccessoryInformation` service;
  - A custom service, _Heartbeat_, to control and monitor the polling of the bridge by homebridge-hue;
  - A `StatelessProgrammableSwitch` service, _Link Button_, tied to the physical link button on the bridge (not yet implemented);
  - A custom service, _Link Button_, to enable linking a new app, without firing the programmable switch (not yet implemented);
  - A custom service, _Touch Link_, to enable touchlink (not yet implemented);
  - A custom service, _Search_, to control and monitor searching for new ZigBee devices (not yet implemented);
  - A custom service for each schedule, to enable/disable the schedule;
  - A custom service for each rule, to enable/disable and monitoring the triggering of that rule.

Note that homebridge-hue uses custom services, to stay away from the `On` and `Active` characteristics.  Otherwise would Siri unintentionally interact with these when controlling the room in which the bridge accessory resides.

Once homebridge-hue will have changed to homebridge's dynamic accessory model (see issue #4), the bridge accessory will hold the bridge username.  This will eliminate the need to edit `config.json`.

#### 2. Hue Motion Sensor

A Hue motion sensor is exposed on the Hue bridge a three different sensor resources:
- A `ZLLPresence` sensor, detecting motion;
- A `ZLLLightLevel` sensor, measuring the light level;
- A `ZLLTemperature` sensor, measuring the temperature.

Each resource is updated independently, and can be enabled/disabled independently.  The Hue motion sensor's battery powers all three functions.

Although not advertised, the Hue motion sensor measures temperature as well.  This shouldn't come as a surprise, as a passive infrared (PIR) sensor is in fact a thermometer that detects motion based on changes in temperature.

#### 3. Hue Dimmer Switch and Hue Tap

A Hue dimmer switch or Hue tap is exposed on the Hue bridge as a single sensor.  The `buttonevent` attribute encodes which button is pressed, or, in case of the dimmer, held or released.  As of iOS 10.3, Apple's Home app supports a programmable switch as an accessory with a `StatelessProgrammableSwitch` service per button.

The custom service holds the sensor attributes that are common to all buttons.  Again, a custom service is used, so Siri won't unintentionally disable the sensor when controlling the room.

#### 4. Luminaires

- A Philips luminaire is exposed on the Hue bridge as multiple lights, one for each module, and groups, a `Luminaire` group for the luminaire itself and a `LightSource` group for each section.
- A dresden elektronik [FLS-PP lp](https://www.dresden-elektronik.de/funktechnik/solutions/wireless-light-control/wireless-ballasts/?L=1) wireless ballast is exposed on the Hue bridge as two different lights, a color light and a color temperature light.
