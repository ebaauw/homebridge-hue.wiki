Homebridge Hue does **not** connect to any Zigbee device itself, it needs a Hue bridge or deCONZ gateway for that.
Consequently, Homebridge Hue can only support devices that are supported by the Hue bridge and/or the deCONZ gateway, or more precisely, by their respective APIs.

Homebridge Hue should support any device this is supported by the [Hue API](https://developers.meethue.com/develop/get-started-2/) or by the [deCONZ REST API](https://dresden-elektronik.github.io/deconz-rest-doc/).
Most devices work out of the box, but some (notably wireless switches) need special handling by Homebridge Hue.
To request support for such a device, please open an issue in GitHub, listing the warning message Homebridge Hue issues for the unknown device.

The Hue API only supports a limited set of Zigbee devices.
While it does support non-Hue ZLL and ZB3 lights, plugs, and wired switches, the Hue bridge won't expose these to HomeKit.
The Hue API only supports (Friends-of-)Hue wireless switches, and Hue sensors.
The Hue bridge exposes these to HomeKit, but not as extensively as Homebridge Hue.
On the other hand, the native HomeKit function uses push notifications, whereas Homebridge Hue needs to poll the bridge, lacking push notification support by the (original) API.  With the API v2, the Hue bridge supports push notifications through an event stream.

When pairing the Hue bridge over Matter to HomeKit, it does expose non-Hue lights, and _Long Press_ on the Hue dimmer, Hue smart button and Hue tap dial switch.  But no support for adaptive lighting.  Note that Matter support is currently in [developer beta](https://developers.meethue.com/matter/).

The deCONZ REST API strives to support all ZB3, ZHA, ZLL, and ZGP devices.
For a list of devices currently supported by deCONZ, see the [deCONZ Wiki](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Supported-Devices).
That page also links to the instructions how to request deCONZ REST API support for another device.

The following table compares the features of:
- The native HomeKit function of the gen-2 (square) Hue bridge;
- The native Matter function of the gen-2 (square) Hue bridge;
- Homebridge Hue connected to a gen-1 (round) or gen-2 (square) Hue bridge; and
- Homebridge deCONZ connected to a deCONZ gateway.

Feature | Hue bridge<br>native (1)| Hue bridge<br>Matter | Hue bridge<br>with Hb Hue| deCONZ<br>with Hb deCONZ
--- | --- | --- | --- | ---
HomeKit Certified | Y | n/a | - | -
Adaptive lighting | Y | - | Y | Y
Configure what resources to expose | - | - | Y | Y
Configure how to expose resources | - | - | Y | Y
Push notifications | Y | Y | (7) | Y
**Zigbee Device Support**
Hue light | Y | Y | Y | Y
Other light | - | (2) | (2) | Y
Hue smart plug | Y | Y | Y | Y
Other smart plug<br>Wired switch | - | - | (2) | Y
Smart plug (with power consumption)<br>Wired switch (with power consumption) | - | - | - | Y
Hue dimmer switch (_Single Press_)<br>Hue smart button (_Single Press_)<br>Hue wall switch module (_Single Press_)<br>Hue tap dial switch (buttons, _Single Press_) | (3) | (3) | (3) | (3)
Hue dimmer switch (_Long Press_)<br>Hue smart button (_Long Press_)<br>Hue wall switch module (_Long Press_)<br>Hue tap dial switch (buttons, _Long Press_) | - | (3) | (3) | (3)
Hue tap dial switch (dial) | - | - | (3) | (3)
Hue tap | (3) | (3) | (3) | (3)
Friends-of-Hue wireless switch (_Single Press_)| (3) | (3) | (3) | (3)
Friends-of-Hue wireless switch (_Long Press_)| - | - | - | (3)
Other wireless switch | - | - | - | (3)
Hue motion sensor<br>Hue outdoor motion sensor | Y | Y | Y | Y
Hue motion sensor (incl. [Eve](https://www.evehome.com/en/eve-app) history)<br>Hue outdoor motion sensor (incl. [Eve](https://www.evehome.com/en/eve-app) history) | - | - | Y | Y
Other motion sensor<br>Other ambient light sensor<br>Other temperature sensor | - | - | - | Y
Hue secure contact sensor | (8) | - | - | Y
Hue secure contact sensor (incl. [Eve](https://www.evehome.com/en/eve-app) history) | - | - | - | Y
Other contact sensor (incl. [Eve](https://www.evehome.com/en/eve-app) history) | - | - | - | Y
Carbon Monoxide (CO) detector | - | - | - | Y
Leak sensor | - | - | - | Y
Smoke detector | - | - | - | Y
Thermostat (incl. [Eve](https://www.evehome.com/en/eve-app) history) | - | - | - | Y
Vibration sensor | - | - | - | Y
Warning Device (siren) | - | - | - | Y
Weather sensor (incl. [Eve](https://www.evehome.com/en/eve-app) history) | - | - | - | Y
Window Covering | - | - | - | Y
**Other Resource Support**
Hue bridge link button | - | - | (4) | -
Virtual Daylight sensor | - | - | (5) | Y
CLIP sensor (incl. [Eve](https://www.evehome.com/en/eve-app) history) | - | - | (6) | Y
Zigbee group | - | - | Y | Y
Zigbee scene | - | - | Y | Y
Schedule | - | - | Y | Y
Rule | - | - | Y | Y

#### Notes
1. Gen-2 (square) Hue bridge only.
2. The Hue bridge only supports ZLL and ZB3 lights, plugs and wired switches.  It does not support ZHA devices.
3. Note that you need a [home hub](https://support.apple.com/en-us/HT207057) to use wireless switches in HomeKit.
4. Gen-1 (round) Hue bridge and gen-2 (square) Hue bridge with api version before v1.31.0.
5. Hue bridge only supports daylight, not sunrise, sunset and extended events.
6. Hue bridge only supports CLIPPresence, CLIPLightLevel, CLIPTemperature, CLIPHumidity, CLIPOpenClose, CLIPGenericFlag, and CLIPGenericStatus.
7. On gen-2 (square) Hue bridges with api version from v1.48.0, the Hue bridge provides push notifications through the API v2 event stream.  Homebridge Hue uses these from version v1.13.31 onwards. 
8. The gen-2 Hue bridge only exposes the Hue secure contact sensor over API v2.  I don't think the gen-1 Hue bridge supports it.  I don't see it over the native HomeKit integration, nor over Matter, even though HomeKit support was [rumoured](https://hueblog.com/2023/11/16/hue-secure-contact-sensor-now-compatible-with-homekit/).