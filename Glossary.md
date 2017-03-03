This page provides an overview of the terminology used in the homebridge-hue Wiki.

Term | Context | Description
---- | ------- | -----------
accessory | HomeKit | The HomeKit representation of a real-world device. <br>A HomeKit-enabled device exposes itself to HomeKit using HAP.  It connects over WiFi, over Bluetooth Low Energy, or through a bridge.
API | HomeKit | The Objective C or Swift API exposed by HomeKit to HomeKit apps, see [HomeKit API Reference](https://developer.apple.com/reference/homekit). <br>This API is _not_ used by homebridge-hue, as it's available only to HomeKit apps on iOS, watchOS, or tvOS. 
API | Hue | The RESTful API exposed by the Hue bridge, see [Philips hue API](https://developers.meethue.com/philips-hue-api). <br>This API is used by homebridge-hue to communicate with a Hue bridge.
attribute | Hue | An attribute of a resource exposed by the Hue bridge API, like `state.on`. <br>Typically, homebridge-hue maps a Hue bridge attribute to a HomeKit characteristic. <br>See [Supported Attributes](Supported-Attributes) for an overview of the Hue bridge attributes supported by homebridge-hue.
automation | HomeKit | Synonymous for HomeKit rule.
bridge | HomeKit | A HomeKit accessory that provides access to other, bridged, HomeKit accessories. <br>homebridge creates a single bridge accessory to provide shared access over WiFi to the HomeKit accessories created by homebridge plugins, like homebridge-hue.  homebridge-hue acts as a gateway, converting HAP to the Hue API.
bridge | Hue | A device that provides access to lights, sensors, and switches.  The Hue "bridge" is actually a gateway as it converts the Hue API over TCP/IP to ZLL over ZigBee. <br>homebridge-hue supports both the v2 (square) and the v1 (round) Hue bridge.
characteristic | HomeKit | A proporty of a HomeKit service that can be read or written by a HomeKit app. <br>Typically, homebridge-hue maps a Hue bridge attribute to a HomeKit characteristic. <br>See [Supported Characteristics](Supported-Characteristics) for an overview of the characteristics used by homebridge-hue.
device | | A real-world device, like a Hue bridge, or a light, sensor, or switch connected to a Hue bridge.  These devices connect to a Hue bridge using ZLL over ZigBee. <br>The Hue API represents a device as one or more resources. <br>HomeKit represents a device as an accessory. <br>See [Supported Devices](Supported-Devices) for an overview of the devices supported by homebridge-hue.
group | HomeKit | A collection of HomeKit services.  Siri can interact with HomeKit groups.
group | Hue | A Hue bridge resource for a collection of light resources.
HAP | HomeKit | HomeKit Accessory Protocol.  The protocol through which a HomeKit-enabled device exposes itself to HomeKit.  This protocol has been implemented by [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS), which is used by homebridge and by homebridge-hue to communicate with HomeKit.  The official documentation for this protocol is available only to Apple MFI partners.
request | Hue |
resource | Hue | A resource exposed by the Hue API, like `/lights/1`, typically representing a _device_. <br>Typically, homebridge-hue maps a Hue bridge resource to a HomeKit service. <br>See [Supported Devices](Supported-Devices) for an overview of the resources per device supported by homebridge-hue.
room | HomeKit | The HomeKit representation of a real-world room.  A HomeKit room contains zero or more HomeKit accessories. <br>homebridge-hue does not support HomeKit rooms, as they are exposed only through the HomeKit API, not through HAP.
room | Hue | The Hue representation of a real-world room.  A Hue bridge room is actually a group, containing zero or more lights. <br>Currently, homebridge-hue supports rooms only as groups.
rule | HomeKit |
rule | Hue | A Hue bridge resource for one to eight conditions and one to eight actions.  Each condition might act as trigger: the actions are executed when the final condition becomes true.
schedule | Hue | A Hue bridge resource for a single action to be executed at a specified time.
scene | HomeKit | A collection of characteristic values.
scene | Hue | A Hue bridge resource for a collection of light state attribute values.
service | HomeKit | The HomeKit representation of a logical device.  A HomeKit accessory contains one or more services.  Siri acts on services rather than accessories.
ZigBee | Hue | The wireless network technology used by the Hue bridge to connect to lights, sensors, and switches. <br>See [What is ZigBee?](http://www.zigbee.org/what-is-zigbee/).
trigger | HomeKit |
ZLL | Hue | ZigBee Light Link.  The protocol used by the Hue bridge to connect to lights, sensors, and switches. <br>See [ZigBee Light Link](http://www.zigbee.org/zigbee-for-developers/applicationstandards/zigbee-light-link/).
zone | HomeKit | A collection of Homekit rooms.