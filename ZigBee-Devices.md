This page provides an overview per manufacturer of the ZCL configuration of the ZigBee Devices connected to my Hue bridge, as reported by deCONZ.  It lists the endpoints and clusters per device type.  Server clusters are in __boldface__.

I joined my RaspBee to the ZigBee network created by my Hue bridge and, after that, these devices where discovered automatically by deCONZ.

TODO:
- Try and touch link a second Hue bridge to a Hue bridge;
- Try and touch link a Hue bridge to a Hue dimmer switch;

### Philips

#### Hue Bridge
Here's the configuration for a second-generation Hue bridge (firmware version 01038390):

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__F2__ | __ZGP__ | | __0061__ ___unknown___
<br>|<br>|   0021   | ZigBee Green Power Proxy
__40__ | __ZLL__ | | __Control Bridge__
<br>|<br>| __1000__ | ZLL Commissioning
<br>|<br>| __0019__ | OTAU
<br>|<br>|   1000   | ZLL Commissioning
<br>|<br>|   0004   | Groups
<br>|<br>|   0005   | Scenes
<br>|<br>|   0000   | Basic
<br>|<br>|   0300   | Color Control
<br>|<br>|   0003   | Identify
<br>|<br>|   0008   | Level Control
<br>|<br>|   0006   | On/Off
__41__ | __ZHA__ | | __Combined Interface__
<br>|<br>|   000F   | Binary Input (Basic)
<br>|<br>|   0406   | Occupancy Sensing
<br>|<br>|   0402   | Temperature Measurement
<br>|<br>|   0405   | Humidify Measurement
<br>|<br>|   FC00   | Vendor Specific
<br>|<br>|   0400   | Illuminance Measurement

Notes:
- A first-generation Hue bridge (firmware version 01036659) looks the same, except for the order of the endpoints: 40, 41, F2 instead of F2, 40, 41.
- The ZGG endpoint matches the Hue lights and, I suspect, the Hue tap.
- The ZLL endpoint matches the Hue lights, except for the ZLL Commissioning server cluster.  As mentioned in the [Hue developer forum](https://developers.meethue.com/content/bridges-zigbee-repeaters), it was possible to (touch?) link two Hue bridges, but the procedure seems to be lost.
- So the Hue bridge does talk ZHA?!
- The Hue motion sensor has corresponding server clusters for the ZHA 0406, 0402, and 0040 clients.
- The Hue dimmer switch has a corresponding server clusters for the ZHA 000F and FC00 clients.  FC00 is used for `buttonevent`.
- When connecting a previously standalone dimmer switch to a Hue bridge (using the Hue app), the bridge can "inherit" the lights from the dimmer switch.  Since the Hue dimmer switch lacks a ZLL Commissioning cluster, I suspect the 000F cluster might be used for this.
- I cannot find a matching server cluster for the ZHA 0405 client.  Apparently Philips considered a ZigBee version of the CLIPHumidity sensor?  However, there doesn't seem to be a ZigBee version of the CLIPOpenClose sensor?

#### Hue Lights
Here's the configuration for a Hue _Extended Color Light_:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__0B__ | __ZLL__ | | __Extended Color Light__
<br>|<br>| __0000__ | Basic
<br>|<br>| __0003__ | Identify
<br>|<br>| __0004__ | Groups
<br>|<br>| __0005__ | Scenes
<br>|<br>| __0006__ | On/Off
<br>|<br>| __0008__ | Level Control
<br>|<br>| __0300__ | Color Control
<br>|<br>| __1000__ | ZLL Commissioning
<br>|<br>|   0019   | OTAU
__F2__ | __ZGP__ | | __0061__ ___unknown___
<br>|<br>| __0021__ | ZigBee Green Power Sink
<br>|<br>|   0021   | ZigBee Green Power Proxy

Notes:
- A Hue _Color Light_ and a Hue _Color Temperature Lights_ have the same configuration.  So does a Hue _Dimmable Light_, except that, of course, it misses the Color Control cluster.
- On the Hue bridge, the `uniqueid` attribute for a Hue light is `00:17:88:01:0x:xx:xx:xx-0b`, matching the ZLL endpoint.

#### Hue Motion Sensor
Here's the configuration for a Hue motion sensor:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__02__ | __ZHA__ | | __Occupancy Sensor__
<br>|<br>| __0000__ | Basic
<br>|<br>| __0001__ | Power Configuration
<br>|<br>| __0003__ | Identify
<br>|<br>| __0406__ | Occupancy Sensing
<br>|<br>| __0400__ | Illuminance Measurement
<br>|<br>| __0402__ | Temperature Measurement
<br>|<br>|   0019   | OTAU
__01__ | __ZLL__ | | __On/Off Sensor__
<br>|<br>| __0000__ | Basic
<br>|<br>|   0000   | Basic
<br>|<br>|   0003   | Identify
<br>|<br>|   0004   | Groups
<br>|<br>|   0006   | On/Off
<br>|<br>|   0008   | Level Control
<br>|<br>|   0300   | Color Control
<br>|<br>|   0005   | Scenes

Notes:
- So the Hue motion sensor does talk ZHA?!
- On the Hue bridge, a Hue motion sensor is exposed as three sensor resources: a ZLLPresence with a `uniqueid` of `00:17:88:01:02:xx:xx:xx-02-0406`, a ZLLLightLevel with `00:17:88:01:02:xx:xx:xx-02-0400`, and a ZLLTemperature with `00:17:88:01:02:xx:xx:xx-02-0402`.  These match the ZHA endpoint and cluster.
- The ZLL endpoint seems to suggest a Hue motion sensor could work standalone, without a Hue bridge, like the Hue dimmer switch?!
- The Hue motion sensor uses standard ZigBee attribute reporting on the 0406, 0400, and 0402 clusters to inform the Hue bridge of changes to motion, light level, or temperature.  It also supports attribute reporting on the 0001 cluster for the battery percentage.

#### Hue Dimmer Switch
Here's the configuration for a Hue dimmer switch (firmware 5.45.1.17846):

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__01__ | __ZLL__ | | __Non-Color-Scene Controller__
<br>|<br>| __0000__ | Basic
<br>|<br>|   0000   | Basic
<br>|<br>|   0003   | Identify
<br>|<br>|   0004   | Groups
<br>|<br>|   0006   | On/Off
<br>|<br>|   0008   | Level Control
<br>|<br>|   0005   | Scenes
__02__ | __ZHA__ | | __000C__ ___unknown___
<br>|<br>| __0000__ | Basic
<br>|<br>| __0001__ | Power Configuration
<br>|<br>| __0003__ | Identify
<br>|<br>| __000F__ | Binary Input (Basic)
<br>|<br>| __FC00__ | Vendor Specific
<br>|<br>|   0019   | OTAU

Notes:
- The Scenes cluster is missing from two of my dimmers, which report as a _Non-Color Controler_ device.  These dimmers have a different label on the back and a different  firmware version (5.45.1.16265).
- So the Hue dimmer switch does talk ZHA?!
- On the Hue bridge, a Hue dimmer switch is exposed as a ZLLSwitch sensor with a `uniqueid` of `00:17:88:01:10:xx:xx:xx-02-fc00`.  This matches the ZHA endpoint and the FC00 cluster.
- The Hue bridge has a corresponding clients for the 000F and FC00 clusters.  The FC00 cluster is used for button events. It's unknown what the 000F cluster is used for.
- The Hue dimmer switch uses standard ZigBee attribute reporting for the FC00 cluster, to send button events to the Hue bridge.  In addition, it sends commands from the 0006 and 0008 clusters, to interact directly with lights.

### Hue tap
The Hue tap doesn't show in the deCONZ gui, but the REST API reports `ep` of `242` which is `0xF2`.

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__F2__ | __ZGP__ | | ?

Notes:
- On the Hue bridge, a Hue tap is exposed as a ZGPSwitch sensor with a `uniqueid` of `00:00:00:00:00:xx:xx:xx-f2`, matching the ZGP endpoint on the Hue bridge and Hue lights.

### Osram

#### Lightify Gateway
Here's the configuration for a Lightify Home Gateway (ZigBee firmware version 1.2.0.68):

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__40__ | __ZLL__ | | __Control Bridge__
<br>|<br>| __1000__ | ZLL Commissioning
<br>|<br>| __0019__ | OTAU
<br>|<br>|   1000   | ZLL Commissioning
<br>|<br>|   0004   | Groups
<br>|<br>|   0005   | Scenes
<br>|<br>|   0000   | Basic
<br>|<br>|   0300   | Color Control
<br>|<br>|   0003   | Identify
<br>|<br>|   0008   | Level Control
<br>|<br>|   0006   | On/Off
__41__ | __ZHA__ | | __Combined Interface__
<br>|<br>|   000F   | Binary Input (Basic)
<br>|<br>|   0406   | Occupancy Sensing
<br>|<br>|   0402   | Temperature Measurement
<br>|<br>|   0405   | Humidify Measurement
<br>|<br>|   FC00   | Vendor Specific
<br>|<br>|   0400   | Illuminance Measurement
__F2__ | __ZGP__ | | __0061__ ___unknown___
<br>|<br>|   0021   | ZigBee Green Power Proxy

Notes:
- This is exactly the same configuration as for a (first-generation) Hue bridge.

#### Lightify Light
Here's the configuration for an Osram E14 bulb:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__03__ | __ZLL__ | | __Color Temperature Light__
<br>|<br>| __1000__ | ZLL Commissioning
<br>|<br>| __0000__ | Basic
<br>|<br>| __0003__ | Identify
<br>|<br>| __0004__ | Groups
<br>|<br>| __0005__ | Scenes
<br>|<br>| __0006__ | On/Off
<br>|<br>| __0008__ | Level Control
<br>|<br>| __0300__ | Color Control
<br>|<br>| __FC0F__ | ? Device Setup
<br>|<br>|   0019   | OTAU

Notes:
- On the Hue bridge, an OSRAM light has a `uniqueid` of `84:18:26:00:00:xx:xx:xx-03`, matching the ZLL endpoint.
- I suspect OSRAM use the FC0F cluster for setting the power-on default.  There's no corresponding client cluster in the Lightify Home Gateway, though.
- The light does support attribute reporting on the 0006, 0008, and 0C00 clusters.

#### Lightify Plug
Here's the configuration for an Osram plug (firmware 01020315):

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__03__ | __ZLL__ | | __On/Off Plug-In Unit__
<br>|<br>| __1000__ | ZLL Commissioning
<br>|<br>| __0000__ | Basic
<br>|<br>| __0003__ | Identify
<br>|<br>| __0004__ | Groups
<br>|<br>| __0005__ | Scenes
<br>|<br>| __0006__ | On/Off
<br>|<br>| __0B04__ | ? Electrical Measurement
<br>|<br>|   0019   | OTAU

Notes:
- On the Hue bridge, an OSRAM plug has a `uniqueid` of `84:18:26:00:00:xx:xx:xx-03`, matching the ZLL endpoint.
- There doesn't seem to be any Electrical Measurement feature in the OSRAM Lightly app.  There's no corresponding client cluster in the Lightify Home Gateway either.

### innr

#### innr Gateway
I've not been able to join the RaspBee to a network created by the innr Gateway.  innr seem to use a different commissioning scheme: their lights only join a network for a short period after they're powered on.

#### innr Bulbs
Here's the configuration for an innr RB 162 dimmable light:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__01__ | __ZLL__ | | __Dimmable Light__
<br>|<br>| __0000__ | Basic
<br>|<br>| __0004__ | Groups
<br>|<br>| __0003__ | Identify
<br>|<br>| __0006__ | On/Off
<br>|<br>| __0008__ | Level Control
<br>|<br>| __0005__ | Scenes
__02__ | __ZLL__ | | 1000 ___unknown___
<br>|<br>| __1000__ | ZLL Commissioning

Notes:
- On the Hue bridge, an innr bulb has a `uniqueid` of `00:15:8d:00:00:xx:xx:xx-01`, matching the first ZLL endpoint.
- Indeed, no over-the-air update for the firmware as innr support had indicated.

#### innr Control Board
Here's the configuration for an innr PL 110 or UC 110, which use the same control board:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__01__ | __ZLL__ | | __Dimmable Light__
<br>|<br>| __0000__ | Basic
<br>|<br>| __0004__ | Groups
<br>|<br>| __0003__ | Identify
<br>|<br>| __0006__ | On/Off
<br>|<br>| __0008__ | Level Control
<br>|<br>| __0005__ | Scenes
<br>|<br>| __FFFF__ | ?
<br>|<br>| __0019__ | OTAU
<br>|<br>|   0000   | Basic
<br>|<br>|   0004   | Groups
<br>|<br>|   0003   | Identify
<br>|<br>|   0006   | On/Off
<br>|<br>|   0008   | Level Control
<br>|<br>|   0005   | Scenes
<br>|<br>|   0019   | OTAU

Notes:
- On the Hue bridge, an innr light has a `uniqueid` of `00:15:8d:00:00:xx:xx:xx-01`, matching the ZLL endpoint.
- Huh, support for over-the-air update for the firmware?
- Huh, no ZLL Commissioning?  Maybe that's why these aren't listed under certified devices on the ZigBee alliance website?
- I've no clue about the FFFF cluster.  Maybe it's the ZLL Commissioning with a wrong cluster ID?  The control board can be touch linked to the Hue bridge.
- The control board seems to be configurable as a ZigBee control device as well.  Physically, it does contain an unused header.  Maybe innr plan to use the same board in their sensors?

### Ikea
Currently, the Ikea Trådfri lights are advertised as not compatible with the Hue bridge.  Curious to find out why, I got myself an E27 980lm Color temperature light with a round, 5-button remote.  The light and the remote work well together, out of the box.  
I touchlinked the light to the Hue bridge, and it responded.  As expected, the light no longer reacts to the remote. So the light joins the ZigBee network created by the Hue bridge without any problem.  
As advertised, the Hue bridge doesn't find the light when searching for new lights, but it does appear in the deCONZ GUI.  The deCONZ REST API picked it up as well:
```json
{
  "etag": "162cd7e2cd4b29553fbe5deea036de83",
  "hascolor": true,
  "manufacturer": "IKEA of Sweden",
  "modelid": "TRADFRI bulb E27 WS�opal 980lm",
  "name": "Light 17",
  "pointsymbol": {},
  "state": {
    "alert": "none",
    "bri": 127,
    "colormode": "ct",
    "ct": 300,
    "effect": "none",
    "hue": 0,
    "on": true,
    "reachable": true,
    "sat": 0,
    "xy": [
      0.46168,
      0.412215
    ]
  },
  "swversion": "1.1.1.1-5.7.2.0",
  "type": "Color temperature light",
  "uniqueid": "00:0b:57:ff:fe:xx:xx:xx-01"
}
```
Likewise, I touch linked the remote to the Hue bridge.  It appears in the deCONZ GUI, so the remote also joins the Hue bridge ZigBee network without any issue.  Neither the Hue bridge, nor the deCONZ REST API finds the remote.

#### Trådfri E27 980lm
Here's the configuration for an Ikea Trådfri E27 980lm bulb:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__01__ | __ZHA__ | | __Color temperature light__
<br>|<br>| __0000__ | Basic
<br>|<br>| __0003__ | Identify
<br>|<br>| __0004__ | Groups
<br>|<br>| __0005__ | Scenes
<br>|<br>| __0006__ | On/Off
<br>|<br>| __0008__ | Level Control
<br>|<br>| __0300__ | Color Control
<br>|<br>| __0B05__ | Diagnostics
<br>|<br>| __1000__ | ZLL commissioning
<br>|<br>|   0005   | Scenes
<br>|<br>|   0019   | OTAU
<br>|<br>|   0020   | Poll Control
<br>|<br>|   1000   | ZLL commissioning

Notes:
- So the light provides the usual clusters, like the other vendor's lights, but on a ZHA endpoint.  This is consistent with the info on the Internet.  No way the Hue bridge is going to accept that.
- The light supports `ct` values from 250 (4000K) to 454 (~2200K).  The box seemed to suggest that it only had three colour temperature settings, but that's a limitation of the remote.
- The light supports attribute reporting for the 0006, 0008, and 0C00 clusters, but you need to write the config, before it can be read.

#### Trådfri remote control
Here's the configuration for an Ikea Trådfri remote control:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__01__ | __ZHA__ | | __Color scene controller__
<br>|<br>| __0000__ | Basic
<br>|<br>| __1000__ | Power Configuration
<br>|<br>| __0003__ | Identify
<br>|<br>| __0009__ | Alarms
<br>|<br>| __0B05__ | Diagnostics
<br>|<br>| __1000__ | ZLL commissioning
<br>|<br>|   0003   | Identify
<br>|<br>|   0004   | Groups
<br>|<br>|   0005   | Scenes
<br>|<br>|   0006   | On/Off
<br>|<br>|   0008   | Level Control
<br>|<br>|   0019   | OTAU
<br>|<br>|   1000   | ZLL commissioning

Notes:
- As with the Trådfri light, it exposes the usual cluster, but on a ZHA endpoint.
- The remote uses commands from the 0006, 0008, and 0005 clusters.  The _Previous_ and _Next_ buttons use non-standard Scene commands to change the colour temperature of Trådfri lights.

### Ubisys
Unisys switches use ZigBee 3.0, so they won't pair with the Hue bridge.  They work with deCONZ.

### Xiaomi
Xiaomi use ZigBee in a very non-standard way, but deCONZ does support some of these devices.