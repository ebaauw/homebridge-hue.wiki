### Devices and Hue Bridge Resources
Through the [Hue API](https://developers.meethue.com/philips-hue-api), a Hue bridge provides access to paired devices, like lights, sensors, and switches.  Applications using this [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) API, like homebridge-hue, connect to the Hue bridge over the Internet protocol (TCP/IP).  The Hue bridge communicates with these paired devices over the [ZigBee](http://www.zigbee.org) network protocol.  There is no direct connection between homebridge-hue and Hue-connected lights, sensors, or switches; the Hue "bridge" acts as a gateway, translating API calls to ZigBee messages.  For each paired device, the Hue bridge provides a RESTful resource, a light or sensor, to interact with the device.

Not all resources provided through the API correspond to paired devices, though.  The bridge config, CLIP sensors, groups, schedules, rules, scenes, resourcelinks, and capabilities are implemented on the bridge.

Some devices, like the Hue motion sensor, some Hue lamps (like the Hue Beyond), and some dresden elektronik wireless ballasts (like the [FLS-PP lp](https://www.dresden-elektronik.de/funktechnik/solutions/wireless-light-control/wireless-ballasts/?L=1)) contain multiple sensors or lights, requiring multiple Hue bridge resources.

### HomeKit Accessories
HomeKit is best understood as a distributed database on iPhones, iPads, and/or AppleTVs linked to the same iCloud account.  This database contains the configuration and state of your virtual home.  These are synced continuously between the iPhones/iPads/AppleTV over iCloud.  A HomeKit app communicates with this database using the [HomeKit API](https://developer.apple.com/reference/homekit).

A HomeKit accessory corresponds to a physical device, accessible to HomeKit.  It can be placed in a room.  An iPhone/iPad/AppleTV communicates with a HomeKit accessory, using the HomeKit Accessory Protocol, HAP, over the Internet protocol (TCP/IP) or Bluetooth Low Energy.  The documentation for HAP is available only to Apple's MFI partners, under strict non-disclosure.  Luckily this protocol has been reverse-engineered and implemented in [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS), on which homebridge is based.  While there is a direct connection between an iPhone/iPad/AppleTV and a HomeKit accessory, there is no direct communication between a HomeKit app and a HomeKit accessory; they communicate by sharing the same HomeKit database, synced over iCloud.  This enables an AppleTV/iPad as Home Hub to communicate with a HomeKit accessory on behalf of a HomeKit app running on another iPhone/iPad, as long as both are connected to iCloud.

A HomeKit bridge is a HomeKit accessory that through its connection provides access to other, bridged, HomeKit accessories.  Both the bridge and the bridged accessory communicate over HAP, but only the bridge needs to be paired with HomeKit.  Note that homebridge provides both a bridge and the bridged accessories to HomeKit.  A homebridge plugin, like homebridge-hue, acts as a gateway, translating HAP (through the homebridge API) to the native protocol of the supported device, in case of homebridge-hue: the Hue API.

An accessory contains multiple services
The table below provides an overview of the Hue bridge (connected) devices supported by homebridge-hue.  For each device, the table shows the corresponding Hue bridge resource the types of the HomeKit services that homebridge-hue creates for the device.  Note that custom services might not be supported by all HomeKit apps.  Services marked with an asterisk (\*) are not yet implemented.

Some devices use multiple resources on the Hue bridge, notably the Hue motion sensor and some Devices marked with an asterisk (\*) Once they will be, the corresponding items marked with a plus (+) will be deprecated.

Device | Resource | Services
------ | -------- | --------
Hue bridge | config | `AccessoryInformation`<br>_(custom)_<br>`StatelessProgrammableSwitch`\* <br>_(custom)_\* <br>_(custom)_\*
Hue bridge | schedule | _(custom)_
Hue bridge | rule | _(custom)_
Hue bridge | scene | _(not supported)_
Hue bridge | resourcelink | _(not supported)_
Hue bridge | capabilities | _(not supported)_
Hue motion sensor\* |  <br>`ZLLPresence` sensor<br>`ZLLLightLevel` sensor<br>`ZLLTemperature` sensor<br><br> | `AccessoryInformation` <br>`MotionSensor` <br>`LightSensor` <br>`TemperatureSensor` <br>`BatteryService`
Hue motion sensor+ | `ZLLPresence` sensor | `AccessoryInformation`<br>`MotionSensor`<br>`BatteryService`
Hue motion sensor+ | `ZLLLightLevel` sensor |  `AccessoryInformation`<br>`LightSensor`<br>`BatteryService`
Hue motion sensor+ | `ZLLTemperature` sensor | `AccessoryInformation`<br>`TemperatureSensor`<br>`BatteryService`
Hue tap | `ZGPSwitch` sensor | `AccessoryInformation`<br> `StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StateFulProgrammableSwitch`
Hue dimmer switch | `ZLLSwitch` sensor | `StatelessProgrammableSwitch`<br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatelessProgrammableSwitch` <br>`StatefulProgrammableSwitch` <br>`BatteryService`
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
On/Off plug-in unit | light | `AccessoryInformation` <br>`Switch`
Dimmable light<br>Dimmable plug-in unit<br>Color temperature light<br>Color light<br>Extended color light | light | `AccessoryInformation` <br>`Lightbulb`
Luminaire* | <br>`Luminaire` group<br>`LightSource` group<br>light | `AccessoryInformation` <br>`Lightbulb` <br>`Lightbulb` <br>`Lightbulb`
Luminaire+ | `Luminaire` group | `AccessoryInformation` <br>`Lightbulb`
Luminaire+ | `LightSource` group | `AccessoryInformation` <br>`Lightbulb`
Luminaire+ | light | `AccessoryInformation` <br>`Lightbulb`
FLS-PP lp\* | <br>light<br>light | `AccessoryInformation` <br>`Lightbulb` <br>`Lightbulb`
FLS-PP lp+ | light | `AccessoryInformation` <br>`Lightbulb`
FLS-PP lp+ | light | `AccessoryInformation` <br>`Lightbulb`
Hue bridge | `LightGroup` group | `AccessoryInformation` <br>`Lightbulb` (or `Switch`)
Hue bridge | `Room` group | `AccessoryInformation` <br>`Lightbulb` (or `Switch`)

## Devices vs Resources
A Hue bridge provides access to wireless devices
Contrary to what its name suggests, a Hue bridge acts as a _gateway_ between  provides access to multiple devices, connected over the [ZigBee](http://www.zigbee.org) network protocol (it's actually a gateway)

The Hue Developer's portal lists the types of [sensors](https://developers.meethue.com/documentation/supported-sensors), [lights](https://developers.meethue.com/documentation/supported-lights), and [luminaires](https://developers.meethue.com/documentation/multisource-luminaires) supported by the Hue bridge.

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
