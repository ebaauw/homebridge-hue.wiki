This page provides an overview per manufacturer of the ZCL configuration of the ZigBee Devices connected to my Hue bridge, as reported by deCONZ.  It lists the endpoints and clusters per device type.  Server clusters are in __boldface__.

I joined my RaspBee to the ZigBee network created by my Hue bridge and, after that, these devices where discovered automatically by deCONZ.

TODO:
- Try and touch link a second Hue bridge to a Hue bridge;
- Try and touch link a Hue bridge to a Hue dimmer switch;
- Try an make the RaspBee join a ZigBee network created by an Osram Lightify gateway.
- Double check that the Lightify Gateway has FC0F and 0B04 client clusters for Device Setup and Electrical Measurement.
- Try and make the RaspBee join a ZigBee network created by an innr gateway.

### Philips

#### Hue Bridge
Here's the configuration for a second-generation Hue bridge:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__F2__ | __ZGP__ | | 0061 ___unknown___
| |   0021   | ZigBee Green Power Proxy
__40__ | __ZLL__ | | __Control Bridge__
| | __1000__ | ZLL Commissioning
| | __0019__ | OTAU
| |   1000   | ZLL Commissioning
| |   0004   | Groups
| |   0005   | Scenes
| |   0000   | Basic
| |   0300   | Color Control
| |   0008   | Level Control
| |   0006   | On/Off
__41__ | __ZHA__ | | __Combined Interface__
| |   000F   | Binary Input (Basic)
| |   0406   | Occupancy Sensing
| |   0402   | Temperature Measurement
| |   0405   | Humidify Measurement
| |   FC00   | ? Device Setup
| |   0400   | Illuminance Measurement

Notes:
- So the Hue bridge does talk ZHA?!
- I suspect the Binary Input (Basic) is used for the `buttonevent` of the Hue dimmer switch.
- Apparently Philips planned for a ZigBee version of the CLIPHumidity sensor?  But no ZigBee version of the CLIPOpenClose sensor?
- The Hue dimmer switch has a corresponding server for the FC00 cluster.  Could it be for keeping track which lights are connected to the dimmer switch using touchlink?  When connecting a previously standalone dimmer switch to a Hue bridge (using the Hue app), the bridge can "inherit" the lights from the dimmer switch.
- The Hue bridge has a ZLL Commissioning server cluster.  As mentioned in the [Hue developer forum](https://developers.meethue.com/content/bridges-zigbee-repeaters), it was possible to (touch?) link two Hue bridges, but the procedure seems to be lost.

#### Hue Lights
Here's the configuration for a Hue _Extended Color Light_:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__02__ | __ZLL__ | | __Extended Color Light__
| | __0000__ | Basic
| | __0003__ | Identify
| | __0004__ | Groups
| | __0005__ | Scenes
| | __0006__ | On/Off
| | __0008__ | Level Control
| | __0300__ | Color Control
| | __1000__ | ZLL Commissioning
| |   0019   | OTAU
__F2__ | __ZGP__ | | 0061 ___unknown___
| | __0021__ | ZigBee Green Power Sink
| |   0021   | ZigBee Green Power Proxy

Notes:
- A Hue _Color Light_ and a Hue _Color Temperature Lights_ have the same configuration.  So does a Hue _Dimmable Light_, except that, of course, it misses the Color Control cluster.

#### Hue Motion Sensor
Here's the configuration for a Hue motion sensor:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__02__ | __ZHA__ | | __Occupancy Sensor__
| | __0000__ | Basic
| | __0001__ | Power Configuration
| | __0003__ | Identify
| | __0406__ | Occupancy Sensing
| | __0400__ | Illuminance Measurement
| | __0402__ | Temperature Measurement
| |   0019   | OTAU
__01__ | __ZLL__ | | __On/Off Sensor__
| | __0000__ | Basic
| |   0000   | Basic
| |   0003   | Identify
| |   0004   | Groups
| |   0006   | On/Off
| |   0008   | Level Control
| |   0300   | Color Control
| |   0005   | Scenes

Notes:
- So the Hue motion sensor does talk ZHA?!
- The 01 endpoint seems to suggest it could work standalone, without a Hue bridge, like the Hue dimmer switch?!

#### Hue Dimmer Switch
Here's the configuration for a Hue dimmer switch:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__01__ | __ZLL__ | | __Non-Color-Scene Controller__
| | __0000__ | Basic
| |   0000   | Basic
| |   0003   | Identify
| |   0004   | Groups
| |   0006   | On/Off
| |   0008   | Level Control
| |   0005   | Scenes
__02__ | __ZHA__ | | 000C
| | __0000__ | Basic
| | __0001__ | Power Configuration
| | __0003__ | Identify
| | __000F__ | Binary Input (Basic)
| | __FC00__ | ? Device Setup
| |   0019   | OTAU

Notes:
- So the Hue dimmer switch does talk ZHA?!
- deCONZ seems to have troubles communicating with the dimmer switches.  Of my six dimmer switches, only two are reporting in the web interface; two show grey, but trying to read attributes through Cluster Info does nothing; two show red and don't even list the discovered endpoints and clusters.
- The Scenes cluster is missing from one of my dimmers, which reports as a _Non-Color Controler_ device.  Not sure if this is due to a deCONZ communication error or different firmware?
- I suspect the Binary Input (Basic) is used for `buttonevent`.
- The Hue bridge has a corresponding client for the FC00 cluster.

### Hue tap
The Hue tap doesn't show in the deCONZ gui.

### Osram

#### Lightify Light
Here's the configuration for an Osram E14 bulb:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__03__ | __ZLL__ | | __Color Temperature Light__
| | __1000__ | ZLL Commissioning
| | __0000__ | Basic
| | __0003__ | Identify
| | __0004__ | Groups
| | __0005__ | Scenes
| | __0006__ | On/Off
| | __0008__ | Level Control
| | __0300__ | Color Control
| | __FC0F__ | ? Device Setup
| |   0019   | OTAU

Notes:
- No support for ZGP proxy.
- I suspect OSRAM use the FC0F cluster for setting the power-on default.

#### Lightify Plug
Here's the configuration for an Osram plug:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__03__ | __ZLL__ | | __On/Off Plug-In Unit__
| | __1000__ | ZLL Commissioning
| | __0000__ | Basic
| | __0003__ | Identify
| | __0004__ | Groups
| | __0005__ | Scenes
| | __0006__ | On/Off
| | __0B04__ | ? Electrical Measurement
| |   0019   | OTAU

Notes:
- I don't remember seeing some Electrical Measurement features in the OSRAM Lightly app.

### innr

#### innr Bulbs
Here's the configuration for an innr RB 162 dimmable light:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__01__ | __ZLL__ | | __Dimmable Light__
| | __0000__ | Basic
| | __0004__ | Groups
| | __0003__ | Identify
| | __0006__ | On/Off
| | __0008__ | Level Control
| | __0005__ | Scenes
__02__ | __ZLL__ | | 1000 ___unknown___
| | __1000__ | ZLL Commissioning

Notes:
- Indeed, no over-the-air update for the firmware as innr support had indicated.
- deCONZ seems to have problems communicating with these lights.  They show red after a while in the deCONZ gui.  When trying to send a command (from cluster info), deCONZ reports _sending failed_.

#### innr Control Board
Here's the configuration for an innr PL 110 or UC 110, which use the same control box:

Endpoint | Profile | Cluster | Name
-------- | ------- | ------- | ----
__01__ | __ZLL__ | | __Dimmable Light__
| | __0000__ | Basic
| | __0004__ | Groups
| | __0003__ | Identify
| | __0006__ | On/Off
| | __0008__ | Level Control
| | __0005__ | Scenes
| | __FFFF__ | ?
| | __0019__ | OTAU
| |   0000   | Basic
| |   0004   | Groups
| |   0003   | Identify
| |   0006   | On/Off
| |   0008   | Level Control
| |   0005   | Scenes
| |   0019   | OTAU

- Huh, support for over-the-air update for the firmware?
- Huh, no ZLL Commissioning?  Maybe that's why these aren't listed under certified devices on the ZigBee alliance website?
- I've no clue about the FFFF cluster.
- The box seems to be configurable as a ZigBee control device as well.  It does contain an unused header.  Maybe innr uses the same board for their gateway?
- deCONZ seems to have problems communicating with these control boards.  They show red after a while in the deCONZ gui.  When trying to send a command (from cluster info), deCONZ reports _sending failed_.