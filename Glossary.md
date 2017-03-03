This pages provides an overview of the terminology used in the homebridge-hue Wiki.

term | context | description
---- | ------- | -----------
API | | Application Programming Interface.
accessory | HomeKit | The HomeKit representation of a physical device.
attribute | Hue | An attribute of a resource exposed by the Hue bridge API, like `state.on`.
device | Hue | A real-world physical device, like the Hue bridge, or a light, sensor, or switch connected to the Hue bridge.  See [Supported Devices](Supported-Devices) for an overview of the devices supported by homebridge-hue.  The Hue bridge represent a devices using one or more resources; HomeKit represents a device as an accessory.
resource | Hue | A resource exposed by the Hue bridge API, like `/lights/1`, typically representing a device.  See [Supported Devices](Supported-Devices) for an overview of the resources per device supported by homebridge-hue.