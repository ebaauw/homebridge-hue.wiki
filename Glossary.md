This pages provides an overview of the terminology used in the homebridge-hue Wiki.

term | context | description
---- | ------- | -----------
accessory | HomeKit | The HomeKit representation of a physical device.  A device exposes itself to HomeKit over HAP.
API | HomeKit | The Application Programming Interface exposed by HomeKit, see [HomeKit API Reference](https://developer.apple.com/reference/homekit).  This API is not used by homebridge-hue, as it's available only to iOS, watchOS, or tvOS apps. 
api | Hue | The Application Programming Interface exposed by the Hue bridge, see [Philips hue API](https://developers.meethue.com/philips-hue-api).  This API is used by homebridge-hue to communicate with a Hue bridge.
attribute | Hue | An attribute of a resource exposed by the Hue bridge API, like `state.on`.
device | Hue | A real-world physical device, like the Hue bridge, or a light, sensor, or switch connected to the Hue bridge.  See [Supported Devices](Supported-Devices) for an overview of the devices supported by homebridge-hue.  The Hue bridge represent a devices using one or more resources; HomeKit represents a device as an accessory.
HAP | HomeKit | The HomeKit Accessory Protocol, through which an accessory exposes itself to HomeKit.  This protocol is used by homebridge and by homebridge-hue to communicate with HomeKit.  The official documentation for this protocol is available only to Apple MFI partners.
resource | Hue | A resource exposed by the Hue bridge API, like `/lights/1`, typically representing a device.  See [Supported Devices](Supported-Devices) for an overview of the resources per device supported by homebridge-hue.