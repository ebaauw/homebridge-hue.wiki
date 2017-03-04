
### ZigBee
The [Philips Hue](http://www2.meethue.com/en-us/about-hue/) wireless lighting system is based on [ZigBee](https://en.wikipedia.org/wiki/ZigBee).  ZigBee is based on the IEEE 802.15.4 standard for personal wireless networks.  While using the same 2.4GHz radio frequency range as WiFi (IEEE 802.11), it's a completely different network, like Bluetooth or DECT.  This means that you need a ZigBee hardware adapter to participate in a ZigBee network.  Devices lacking such hardware, like a computer or smartphone, need the help of a ZigBee gateway device, like a Hue bridge, to communicate with ZigBee lights, sensors or switches.

On top of IEEE 802.15.4, the [ZigBee Alliance](http://www.zigbee.org) standardises protocols for interoperability between ZigBee devices from different vendors.  However ZigBee defines multiple protocols, much like Bluetooth defines multiple profiles.  For devices to communicate, they need to have a common protocol.  A Hue bridge and Hue-connected lights, sensors, and switches communicate over the ZigBee Light Link (ZLL) protocol.  Other vendors might use the ZigBee Home Automation (ZHA) protocol instead, notably for sensors and switches, but sometimes also for lights (Ikea trådfri or OSRAM Lightify in North America).  While a ZHA network controller typically can communicate with ZLL devices, a ZLL network controller, like a Hue bridge, cannot communicate with ZHA devices.

A Hue bridge creates a ZigBee Light Link (ZLL) network, much like a WiFi router or access point creates a WiFi network.  Traffic over the ZLL network is encrypted using a secret key.  When a device joins the ZLL network, it receives the encryption key from the Hue bridge.  Once a device has joined a ZLL network, it only communicates with devices in the same network, until it is reset.  There is no way to reset manually a Philips Hue light.  It's also possible to "steal" a device from its network, forcing it to join another network, using TouchLink.  This only works if the device is at close proximity (10cm) to the network controller.  
When a Hue dimmer switch is paired directly with a light, the switch creates a ZLL network by itself.  A light can only join one ZLL network at a time, it is either controlled by the Hue dimmer switch or by the Hue bridge.

When a Hue bridge searches for new devices, it broadcasts a message on the ZLL network.  Devices on the network and devices that haven't yet joined a network announce their presence in response.  The Hue bridge then sets up the resource(s) for each device.  
When the Hue bridge resource is deleted, the Hue bridge sends a reset message to the corresponding device.  The device forgets the network key so it can be discovered by another network controller.  In case the communication between the bridge and device fails (because the device is disconnected from power or out of reach), the device remains part of the ZLL network and continues to react to broadcast messages, until it is reset or joins another network through TouchLink.  
When a device is reset manually, the Hue bridge resource continues to exist, but the bridge won't be able to contact the device, marking it unreachable.  When the device re-joins the bridge network (e.g. by Touchlink), the bridge continues to use the existing configuration.

### Hue API


RESTful
Resources
Attributes
### Meethue portal
