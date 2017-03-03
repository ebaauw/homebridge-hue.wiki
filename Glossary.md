This page provides an overview of the terminology used in the homebridge-hue Wiki.

Term | Context | Description
---- | ------- | -----------
accessory | HomeKit | The HomeKit representation of a HomeKit-enabled physical device.  A HomeKit-enabled device exposes itself to HomeKit using HAP over WiFi or Bluetooth Low Energy, or through a bridge.
API | HomeKit | The Application Programming Interface exposed by HomeKit, see [HomeKit API Reference](https://developer.apple.com/reference/homekit).  This API is not used by homebridge-hue, as it's available only to iOS, watchOS, or tvOS apps. 
API | Hue | The Application Programming Interface exposed by the Hue bridge, see [Philips hue API](https://developers.meethue.com/philips-hue-api).  This API is used by homebridge-hue to communicate with a Hue bridge.
attribute | Hue | An attribute of a resource exposed by the Hue bridge API, like `state.on`.
bridge | HomeKit | A HomeKit accessory that provides shared access to other, bridged, HomeKit accessories.  homebridge creates a single bridge accessory to provide shared access over WiFi to the HomeKit accessories created by homebridge plugins.  Each homebridge plugin acts as a gateway, converting HAP to the device native protocol.
bridge | Hue | A device that provides access to ZLL lights, sensors, and switches.  The Hue "bridge" is actually a gateway as it converts the Hue API over TCP/IP to ZLL over ZigBee.  homebridge-hue supports both the v2 (square) and the v1 (round) Hue bridge.
device | Hue | A real-world physical device, like the Hue bridge, or a light, sensor, or switch connected to the Hue bridge.  Devices connect to the Hue bridge using ZLL over ZigBee. <br>See [Supported Devices](Supported-Devices) for an overview of the devices supported by homebridge-hue. <br>The Hue bridge represents a devices as one or more resources.  <br>HomeKit represents a device as an accessory.
HAP | HomeKit | The HomeKit Accessory Protocol, through which an accessory exposes itself to HomeKit.  This protocol is used by homebridge and by homebridge-hue to communicate with HomeKit.  The official documentation for this protocol is available only to Apple MFI partners.
resource | Hue | A resource exposed by the Hue bridge API, like `/lights/1`, typically representing a device. <br>See [Supported Devices](Supported-Devices) for an overview of the resources per device supported by homebridge-hue.
ZigBee | Hue | The wireless network technology used by the Hue bridge to connect to lights, sensors, and switches. <br>See [What is ZigBee?](http://www.zigbee.org/what-is-zigbee/).
ZLL | Hue | The protocol used by the Hue bridge to connect to lights, sensors, and switches. <br>See [ZigBee Light Link](http://www.zigbee.org/zigbee-for-developers/applicationstandards/zigbee-light-link/).